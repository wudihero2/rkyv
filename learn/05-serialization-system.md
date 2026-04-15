# rkyv 序列化系統：Writer、Allocator、Sharing

## 一、序列化系統架構

rkyv 的序列化器（Serializer）由三個獨立的組件組合而成：

```
Serializer<W, A, S>
├── W: Writer      — 負責把 bytes 寫到哪裡（buffer? 檔案?）
├── A: Allocator   — 負責提供序列化過程中的暫存空間
└── S: Sharing     — 負責處理共享指標（Rc、Arc）的去重
```

### 源碼：`rkyv/src/ser/mod.rs`

```rust
pub struct Serializer<W, A, S> {
    pub writer: W,
    pub allocator: A,
    pub sharing: S,
}

impl<W, A, S> Serializer<W, A, S> {
    pub fn new(writer: W, allocator: A, sharing: S) -> Self {
        Self { writer, allocator, sharing }
    }

    pub fn into_writer(self) -> W {
        self.writer
    }
}
```

為什麼要分三個組件？

**因為不同場景需要不同組合**：

| 場景 | Writer | Allocator | Sharing |
|------|--------|-----------|---------|
| 一般應用 | AlignedVec | Arena | Share |
| 嵌入式系統 | Buffer（固定大小） | SubAllocator（固定大小） | Unshare |
| 串流到檔案 | IoWriter | Arena | Share |
| 沒有 Rc/Arc | 任意 | 任意 | Unshare |

---

## 二、Writer — 把 bytes 寫到哪裡

### 核心 Trait

```rust
// 追蹤寫入位置
pub trait Positional {
    fn pos(&self) -> usize;  // 目前寫了多少 bytes
}

// 寫入 bytes
pub trait Writer<E>: Positional {
    fn write(&mut self, bytes: &[u8]) -> Result<(), E>;
}
```

### WriterExt — 實用的擴展方法

```rust
pub trait WriterExt<E>: Writer<E> {
    /// 填充 padding bytes（全填 0）
    fn pad(&mut self, padding: usize) -> Result<(), E> {
        const ZEROES: [u8; 64] = [0; 64];
        // 用 64 bytes 的零陣列重複寫入
        let mut remaining = padding;
        while remaining > 0 {
            let len = remaining.min(64);
            self.write(&ZEROES[..len])?;
            remaining -= len;
        }
        Ok(())
    }

    /// 對齊到指定邊界
    fn align(&mut self, align: usize) -> Result<usize, E> {
        let mask = align - 1;
        let pad = match self.pos() & mask {
            0 => 0,             // 已經對齊了
            x => align - x,     // 需要填充 align - x 個 bytes
        };
        self.pad(pad)?;
        Ok(self.pos())
    }

    /// 對齊到型別 T 的對齊需求
    fn align_for<T>(&mut self) -> Result<usize, E> {
        self.align(align_of::<T>())
    }

    /// 序列化一個值到對齊的位置
    unsafe fn resolve_aligned<T: Archive + ?Sized>(
        &mut self,
        value: &T,
        resolver: T::Resolver,
    ) -> Result<usize, E> {
        let pos = self.align_for::<T::Archived>()?;
        // 分配空間
        let archived_bytes = /* ... */;
        // 呼叫 value.resolve(resolver, out) 把 archived 版本寫入
        value.resolve(resolver, Place::new(pos, archived_bytes));
        // 把結果寫入 writer
        self.write(archived_bytes)?;
        Ok(pos)
    }
}
```

### Writer 實作 1：Buffer（固定大小、no_std 可用）

```rust
// rkyv/src/ser/writer/core.rs

/// 固定大小的 buffer，適用於 no_std 環境
pub struct Buffer<'a> {
    ptr: NonNull<u8>,
    cap: usize,
    len: usize,
    _phantom: PhantomData<&'a mut [u8]>,
}

impl<E: Source> Writer<E> for Buffer<'_> {
    fn write(&mut self, bytes: &[u8]) -> Result<(), E> {
        if bytes.len() > self.cap - self.len {
            // 超出容量！回傳錯誤
            fail!(BufferOverflow {
                pos: self.len,
                bytes_needed: bytes.len(),
                archive_len: self.cap,
            });
        } else {
            // 複製 bytes 到 buffer
            unsafe {
                copy_nonoverlapping(
                    bytes.as_ptr(),
                    self.ptr.as_ptr().add(self.len),
                    bytes.len(),
                );
            }
            self.len += bytes.len();
            Ok(())
        }
    }
}
```

使用範例：
```rust
// 在 stack 上分配 256 bytes 的 buffer
let mut output = Align([MaybeUninit::<u8>::uninit(); 256]);
let buffer = Buffer::from(&mut *output);

// 序列化到這個 buffer
let bytes = rkyv::api::low::to_bytes_in_with_alloc::<_, _, Failure>(
    &value,
    buffer,
    SubAllocator::new(&mut alloc),
)?;
```

### Writer 實作 2：AlignedVec（動態成長）

```rust
// rkyv/src/ser/writer/alloc.rs

impl<const A: usize, E: Source> Writer<E> for AlignedVec<A> {
    fn write(&mut self, bytes: &[u8]) -> Result<(), E> {
        // 自動成長！不會 overflow
        self.extend_from_slice(bytes);
        Ok(())
    }
}
```

### Writer 實作 3：IoWriter（寫入檔案或網路）

```rust
// rkyv/src/ser/writer/alloc.rs

pub struct IoWriter<W> {
    inner: W,     // 任何實作 std::io::Write 的東西
    pos: usize,   // 手動追蹤位置
}

impl<W: io::Write, E: Source> Writer<E> for IoWriter<W> {
    fn write(&mut self, bytes: &[u8]) -> Result<(), E> {
        self.inner.write_all(bytes).into_error()?;
        self.pos += bytes.len();
        Ok(())
    }
}
```

使用範例：
```rust
use std::fs::File;

let file = File::create("data.bin")?;
let writer = IoWriter::new(file);
let bytes = rkyv::api::high::to_bytes_in::<_, rancor::Error>(&data, writer)?;
```

---

## 三、Allocator — 暫存空間

### 為什麼序列化需要暫存空間？

想像你在序列化一個 `Vec<String>`：

```rust
let names: Vec<String> = vec!["Alice".into(), "Bob".into(), "Charlie".into()];
```

序列化過程：
1. 先序列化每個 String 的內容到 buffer
2. 收集每個 String 的 resolver（位置資訊）
3. 然後序列化 Vec 的元素陣列

問題：步驟 2 需要一個地方存放 resolvers！但 resolvers 的數量在編譯時不知道（Vec 的長度是動態的）。

**Allocator 就是提供這個暫存空間的**。

### 核心 Trait

```rust
pub unsafe trait Allocator<E> {
    /// 分配一塊暫存記憶體（push 到 stack 上）
    unsafe fn push_alloc(&mut self, layout: Layout) -> Result<NonNull<[u8]>, E>;

    /// 釋放最近一次分配的記憶體（pop 掉 stack 頂端）
    unsafe fn pop_alloc(&mut self, ptr: NonNull<u8>, layout: Layout) -> Result<(), E>;
}
```

注意：這是 LIFO（後進先出）的！像堆疊一樣。

### Allocator 實作 1：SubAllocator（固定大小、no_std 可用）

```rust
// rkyv/src/ser/allocator/core.rs

pub struct SubAllocator<'a> {
    bytes: NonNull<u8>,
    used: usize,      // 已使用的空間
    size: usize,      // 總容量
    _phantom: PhantomData<&'a mut [u8]>,
}

unsafe impl<E: Source> Allocator<E> for SubAllocator<'_> {
    unsafe fn push_alloc(&mut self, layout: Layout) -> Result<NonNull<[u8]>, E> {
        // 計算對齊後的位置
        let pos = self.bytes.as_ptr() as usize + self.used;
        let pad = 0usize.wrapping_sub(pos) % layout.align();

        if pad + layout.size() <= self.size - self.used {
            // 有空間！
            let ptr = self.bytes.as_ptr().add(self.used + pad);
            self.used += pad + layout.size();
            Ok(NonNull::new_unchecked(
                slice_from_raw_parts_mut(ptr, layout.size())
            ))
        } else {
            // 空間不夠！
            fail!(OutOfSpaceError { layout });
        }
    }

    unsafe fn pop_alloc(&mut self, ptr: NonNull<u8>, _: Layout) -> Result<(), E> {
        // 直接把 used 退回到 ptr 的位置（LIFO）
        self.used = ptr.as_ptr() as usize - self.bytes.as_ptr() as usize;
        Ok(())
    }
}
```

圖解：

```
SubAllocator 的記憶體：
┌────────────────────────────────────────────┐
│ ████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░│
│ ← used 區域 →  ← 可用區域 →               │
└────────────────────────────────────────────┘

push_alloc(64 bytes) 後：
┌────────────────────────────────────────────┐
│ ████████████████████████████████████░░░░░░░│
│ ← 原本的 + 新分配的 →               ← 剩餘 │
└────────────────────────────────────────────┘

pop_alloc() 後（退回）：
┌────────────────────────────────────────────┐
│ ████████████████░░░░░░░░░░░░░░░░░░░░░░░░░░│
│ ← 回到原本的 used →                       │
└────────────────────────────────────────────┘
```

### Allocator 實作 2：Arena（自動成長）

```rust
// rkyv/src/util/alloc/arena.rs

pub struct Arena {
    head_ptr: NonNull<Block>,  // 指向記憶體區塊鏈結串列
}

struct Block {
    next_ptr: NonNull<Block>,  // 指向下一個區塊
    next_size: usize,          // 下一個區塊的大小
    // ... 區塊本身的記憶體在 Block 結構後面
}
```

Arena 的優點：
- 自動成長：空間不夠時自動分配新的 Block
- 可重用：`arena.acquire()` 取得 handle，用完後自動回收
- 效能好：不需要每次都 malloc/free

```rust
let arena = Arena::with_capacity(1024);  // 預設 1024 bytes

// 每次序列化都用 acquire() 取得 handle
for data in &all_data {
    let mut serializer = Serializer::new(
        AlignedVec::new(),
        arena.acquire(),  // 取得 handle
        Share::new(),
    );
    // ... 序列化 ...
}
// handle 被 drop 時，Arena 的記憶體不會被釋放，可以被下次 acquire() 重用
```

---

## 四、Sharing — 共享指標去重

### 問題場景

```rust
use std::sync::Arc;

let shared = Arc::new("hello".to_string());
let data = (Arc::clone(&shared), Arc::clone(&shared));
//          ↑ 兩個 Arc 指向同一個 String！
```

如果不做去重，序列化時 "hello" 會被寫兩次，浪費空間。而且反序列化後兩個 Arc 會指向不同的 String，語意不對。

### 核心 Trait

```rust
pub trait Sharing<E> {
    /// 開始序列化一個共享的值
    fn start_sharing(&mut self, address: usize) -> SharingState;

    /// 完成序列化
    fn finish_sharing(&mut self, address: usize, pos: usize) -> Result<(), E>;
}

pub enum SharingState {
    Started,          // 第一次見到這個位址 → 請序列化它
    Pending,          // 正在序列化中（循環引用！錯誤！）
    Finished(usize),  // 已經序列化過了，在 buffer 的 pos 位置
}
```

### 使用流程

```rust
// 在 SharingExt 中的 serialize_shared 方法（簡化）
fn serialize_shared<T>(&mut self, value: &T) -> Result<usize, E> {
    let address = value as *const T as usize;

    match self.start_sharing(address) {
        SharingState::Started => {
            // 第一次！序列化它
            let pos = value.serialize_unsized(self)?;
            self.finish_sharing(address, pos)?;
            Ok(pos)
        }
        SharingState::Finished(pos) => {
            // 之前已經序列化過了！直接回傳位置
            Ok(pos)
        }
        SharingState::Pending => {
            // 循環引用！這不行
            Err(CyclicSharedPointerError)
        }
    }
}
```

### Sharing 實作 1：Unshare（不去重）

```rust
pub struct Unshare;

impl<E> Sharing<E> for Unshare {
    fn start_sharing(&mut self, _: usize) -> SharingState {
        SharingState::Started  // 永遠回傳「請序列化」
    }
    fn finish_sharing(&mut self, _: usize, _: usize) -> Result<(), E> {
        Ok(())  // 什麼都不做
    }
}
```

### Sharing 實作 2：Share（用 HashMap 去重）

```rust
pub struct Share {
    shared_address_to_pos: HashMap<usize, Option<usize>>,
    //                              ↑ 原始記憶體位址  ↑ buffer 中的位置
    //                              None = 正在序列化中
    //                              Some(pos) = 已完成，在 pos
}

impl<E: Source> Sharing<E> for Share {
    fn start_sharing(&mut self, address: usize) -> SharingState {
        match self.shared_address_to_pos.entry(address) {
            Entry::Vacant(vacant) => {
                vacant.insert(None);  // 標記為「正在處理」
                SharingState::Started
            }
            Entry::Occupied(occupied) => {
                if let Some(pos) = occupied.get() {
                    SharingState::Finished(*pos)  // 已完成
                } else {
                    SharingState::Pending  // 循環引用！
                }
            }
        }
    }

    fn finish_sharing(&mut self, address: usize, pos: usize) -> Result<(), E> {
        *self.shared_address_to_pos.get_mut(&address).unwrap() = Some(pos);
        Ok(())
    }
}
```

---

## 五、反序列化的 Pooling（共享指標池）

Pooling 是 Sharing 的反向操作：

```
序列化時：
  Arc<String> "hello" 在位址 0x1000
  Arc<String> "hello" 在位址 0x1000（同一個）
  → Sharing 去重：只寫一次，記錄位置

反序列化時：
  讀到 archived Arc，需要還原成 Arc<String>
  → Pooling：第一次見到 → 分配新的 Arc
  → Pooling：第二次見到 → 回傳同一個 Arc（clone）
```

### 核心 Trait

```rust
pub trait Pooling<E> {
    fn start_pooling(&mut self, address: usize) -> PoolingState;
    unsafe fn finish_pooling(
        &mut self,
        address: usize,
        ptr: ErasedPtr,
        drop: unsafe fn(ErasedPtr),
    ) -> Result<(), E>;
}

pub enum PoolingState {
    Started,              // 第一次見到 → 請反序列化
    Pending,              // 循環引用
    Finished(ErasedPtr),  // 已反序列化 → 這是指標
}
```

---

## 六、高階 vs 低階 API

### 高階 API（`rkyv/src/api/high/mod.rs`）

```rust
// 型別別名
pub type HighSerializer<W, A, E> = Strategy<Serializer<W, A, Share>, E>;
pub type HighDeserializer<E> = Strategy<Pool, E>;
```

用 `Share`（去重）和 `Pool`（共享指標池）。

```rust
// 最簡單的用法
pub fn to_bytes<E>(value: &impl Serialize<...>) -> Result<AlignedVec, E> {
    // 自動建立 Arena、Share
    let mut arena = Arena::new();
    let mut serializer = Serializer::new(
        AlignedVec::new(),
        arena.acquire(),
        Share::new(),
    );
    serialize_using(value, &mut serializer)?;
    Ok(serializer.into_writer())
}

// 反序列化
pub fn from_bytes<T, E>(bytes: &[u8]) -> Result<T, E> {
    let archived = access::<T::Archived, E>(bytes)?;  // 驗證 + 存取
    deserialize_using(archived, &mut Pool::new())       // 用 Pool 反序列化
}
```

### 低階 API（`rkyv/src/api/low/mod.rs`）

```rust
// 型別別名
pub type LowSerializer<W, A, E> = Strategy<Serializer<W, A, ()>, E>;
pub type LowDeserializer<E> = Strategy<(), E>;
```

用 `()`（不去重、不池化）。

```rust
// 需要自己提供 writer 和 allocator
pub fn to_bytes_in_with_alloc<W, A, E>(
    value: &impl Serialize<LowSerializer<W, A, E>>,
    writer: W,
    alloc: A,
) -> Result<W, E> {
    let mut serializer = Serializer::new(writer, alloc, ());
    serialize_using(value, &mut serializer)?;
    Ok(serializer.into_writer())
}
```

---

## 七、完整序列化流程圖

```
使用者呼叫 to_bytes(&player)
         │
         ▼
┌─────────────────────────┐
│ 建立 Serializer         │
│ Writer: AlignedVec      │
│ Allocator: Arena        │
│ Sharing: Share          │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ serialize_using()       │
│                         │
│ 1. player.serialize()   │──→ 遞迴序列化所有欄位
│    │                    │
│    ├→ name.serialize()  │──→ 把 "Alice" 寫入 Writer → 回傳 StringResolver{pos:0}
│    │                    │
│    ├→ score.serialize() │──→ u32 不需要寫依賴 → 回傳 ()
│    │                    │
│    └→ 回傳 PlayerResolver │
│                         │
│ 2. align_for::<ArchivedPlayer>() │──→ Writer 寫入 padding bytes
│                         │
│ 3. resolve_aligned()    │──→ 用 Resolver 建構 ArchivedPlayer
│    │                    │    （設定 name 的相對指標指向 "Alice"）
│    └→ 寫入 ArchivedPlayer │
│                         │
└────────┬────────────────┘
         │
         ▼
┌─────────────────────────┐
│ 回傳 AlignedVec         │
│                         │
│ [A l i c e] [pad] [ArchivedPlayer]  │
│  ↑                 ↑ name.offset=-X │
│  └─────────────────┘                │
└─────────────────────────┘
```

---

## 八、小結

| 組件 | 職責 | no_std 版 | alloc 版 |
|------|------|-----------|----------|
| Writer | 寫入 bytes | Buffer | AlignedVec / IoWriter |
| Allocator | 暫存空間 | SubAllocator | Arena |
| Sharing | 共享指標去重 | Unshare | Share |
| Pooling | 共享指標池化 | Unpool | Pool |

這種組合式設計讓 rkyv 可以在各種環境下使用：
- 嵌入式系統：Buffer + SubAllocator + Unshare
- 伺服器應用：AlignedVec + Arena + Share
- 串流處理：IoWriter + Arena + Share

下一篇會介紹 derive macro 是怎麼自動幫你產生這些程式碼的。
