# rkyv Archived 型別深入解析

## 一、總覽

rkyv 為每個常見的 Rust 型別都提供了對應的 "Archived" 版本。這些 Archived 型別的記憶體布局是精心設計的，讓它們可以直接從 bytes buffer 中讀取，不需要反序列化。

| 原始型別 | Archived 型別 | 檔案位置 |
|----------|--------------|---------|
| `u32`, `i64`, `f32` 等 | `ArchivedU32`, `ArchivedI64`, `ArchivedF32` | `primitive.rs` |
| `Vec<T>` | `ArchivedVec<T>` | `vec.rs` |
| `String` | `ArchivedString` | `string/mod.rs` |
| `Box<T>` | `ArchivedBox<T>` | `boxed.rs` |
| `Option<T>` | `ArchivedOption<T>` | `option.rs` |
| `HashMap<K,V>` | `ArchivedHashMap<K,V>` | `collections/swiss_table/map.rs` |

---

## 二、原始型別（Primitives）

### 源碼位置：`rkyv/src/primitive.rs`

### 為什麼原始型別也需要 Archived 版本？

因為不同的電腦可能有不同的**端序**（byte order）：

```
u32 的值 0x01020304

大端序（Big Endian）：    01 02 03 04  （人類閱讀順序）
小端序（Little Endian）： 04 03 02 01  （多數 x86 CPU 使用）
```

如果你在小端序電腦上序列化，傳給大端序電腦，數字就會讀錯！

### rkyv 的解法

使用 `rend` crate 提供的端序明確型別：

```rust
// 根據 feature flag 選擇端序
// 預設是小端序 + 對齊
pub type ArchivedU32 = u32_le;    // 小端序、對齊的 u32
pub type ArchivedI64 = i64_le;    // 小端序、對齊的 i64
pub type ArchivedF32 = f32_le;    // 小端序、對齊的 f32

// 如果開了 big_endian feature：
pub type ArchivedU32 = u32_be;    // 大端序、對齊的 u32

// 如果開了 unaligned feature：
pub type ArchivedU32 = u32_ule;   // 小端序、不對齊的 u32
```

### 指標寬度型別

```rust
// 指標相關的型別用固定寬度（預設 32 位元）
pub type FixedUsize = u32;                    // 固定的 usize
pub type ArchivedUsize = ArchivedU32;         // 固定寬度的 archived usize
pub type FixedIsize = i32;
pub type ArchivedIsize = ArchivedI32;
```

為什麼指標寬度預設 32 位元而不是 64 位元？
- 因為大多數序列化的資料量不會超過 4GB
- 32 位元的指標只佔 4 bytes，64 位元佔 8 bytes
- 用 32 位元可以節省空間
- 如果真的需要 > 4GB，可以開 `pointer_width_64` feature

---

## 三、ArchivedVec — Vec 的零拷貝版

### 源碼位置：`rkyv/src/vec.rs`

### 記憶體布局

```rust
#[repr(C)]
pub struct ArchivedVec<T> {
    ptr: RelPtr<T>,       // 相對指標，指向元素陣列
    len: ArchivedUsize,   // 元素數量
}
```

圖解：

```
ArchivedVec 本身（在 buffer 後端）：
┌──────────────────┬──────────────┐
│ RelPtr (8 bytes) │ len (4 bytes)│
│ offset = -20     │ len = 3      │
└────────┬─────────┴──────────────┘
         │
         │ offset = -20（往前 20 bytes）
         ▼
┌────────┬────────┬────────┐
│ T[0]   │ T[1]   │ T[2]   │  ← 元素陣列（在 buffer 前端）
└────────┴────────┴────────┘
```

### 零拷貝存取

```rust
impl<T> ArchivedVec<T> {
    /// 取得指向元素陣列的指標
    pub fn as_ptr(&self) -> *const T {
        unsafe { self.ptr.as_ptr() }
    }

    /// 取得 slice
    pub fn as_slice(&self) -> &[T] {
        unsafe {
            core::slice::from_raw_parts(self.as_ptr(), self.len())
        }
    }

    /// 取得長度
    pub fn len(&self) -> usize {
        from_archived!(self.len) as usize
    }
}

// 可以直接當 slice 用！
impl<T> Deref for ArchivedVec<T> {
    type Target = [T];
    fn deref(&self) -> &[T] {
        self.as_slice()
    }
}
```

### 序列化（簡化）

```rust
// 從 slice 序列化
pub fn serialize_from_slice<T, S>(slice: &[T], serializer: &mut S)
    -> Result<VecResolver, S::Error>
{
    // 1. 檢查是否可以用 Copy 最佳化
    if T::COPY_OPTIMIZATION.is_enabled() {
        // 直接 memcpy 整個 slice 的 bytes
        let pos = serializer.align_for::<T>()?;
        serializer.write(as_bytes(slice))?;
        return Ok(VecResolver { pos });
    }

    // 2. 逐一序列化每個元素
    for item in slice {
        item.serialize(serializer)?;  // 先序列化依賴
    }

    // 3. 為每個元素在 buffer 中分配空間
    let pos = serializer.align_for::<T>()?;
    for (item, resolver) in slice.iter().zip(resolvers) {
        serializer.resolve_aligned(item, resolver)?;
    }

    Ok(VecResolver { pos })
}
```

### 使用範例

```rust
use rkyv::{Archive, Serialize, Deserialize, to_bytes, access};

let numbers: Vec<u32> = vec![1, 2, 3, 4, 5];
let bytes = to_bytes::<rancor::Error>(&numbers).unwrap();

// 零拷貝讀取
let archived = access::<rkyv::Archived<Vec<u32>>, rancor::Error>(&bytes).unwrap();

// 直接當 slice 用
assert_eq!(archived.len(), 5);
assert_eq!(archived[0], 1);  // 直接讀取 buffer，不用分配記憶體！

// 也可以迭代
for item in archived.iter() {
    println!("{}", item);
}
```

---

## 四、ArchivedString — String 的零拷貝版

### 源碼位置：`rkyv/src/string/mod.rs` 和 `string/repr.rs`

### 記憶體布局（重點！有兩種模式）

```rust
#[repr(transparent)]
pub struct ArchivedString {
    repr: ArchivedStringRepr,
}

// repr 是一個 union（聯合體）—— 同一塊記憶體有兩種解讀方式
pub union ArchivedStringRepr {
    inline: InlineRepr,          // 模式 1：短字串直接塞在結構裡
    out_of_line: OutOfLineRepr,  // 模式 2：長字串用指標
}
```

### 模式 1：內嵌短字串（≤ 24 bytes）

```
ArchivedString（24 bytes）：
┌─────────────────────────────────────────────────┐
│ H e l l o \0 \0 \0 \0 \0 \0 ... \0  len_byte   │
│ ← 23 bytes 的字串內容 →               ← 1 byte │
└─────────────────────────────────────────────────┘

len_byte 的高兩位不是 10 → 代表是內嵌模式
len_byte 的低六位 = 字串長度（最多 23）
```

優點：
- 不需要額外的指標跳轉
- 字串就在結構體裡，cache 友善
- 大多數現實中的字串（名字、ID、URL 路徑元件）都很短

### 模式 2：外部長字串（> 24 bytes）

```
ArchivedString（24 bytes）：
┌──────────────────┬──────────────────┐
│ len (with flags) │ offset (signed)  │
│ 高兩位 = 10      │ 指向字串內容      │
│ 其餘位 = 長度     │                  │
└──────────────────┴────────┬─────────┘
                            │
                            │ (相對指標)
                            ▼
               ┌───────────────────────────┐
               │ A very long string ...    │
               └───────────────────────────┘
```

### 判斷是哪種模式

```rust
impl ArchivedStringRepr {
    pub fn is_inline(&self) -> bool {
        // 看第一個 byte 的高兩位
        // 如果不是 10（二進制），就是內嵌模式
        unsafe { self.inline.bytes[0] & 0xc0 != 0x80 }
    }
}
```

為什麼用 `10` 做標記？
- UTF-8 的續接位元組（continuation byte）以 `10` 開頭
- 但 UTF-8 字串的第一個位元組不可能是 `10` 開頭
- 所以如果第一個 byte 的高兩位是 `10`，就代表這不是字串內容，而是外部模式的 len 欄位

### 零拷貝存取

```rust
impl ArchivedString {
    pub fn as_str(&self) -> &str {
        self.repr.as_str()
    }

    pub fn len(&self) -> usize {
        self.repr.len()
    }
}

// 可以直接當 &str 用
impl Deref for ArchivedString {
    type Target = str;
    fn deref(&self) -> &str {
        self.as_str()
    }
}
```

### 使用範例

```rust
let name = String::from("Alice");
let bytes = to_bytes::<rancor::Error>(&name).unwrap();

let archived = access::<rkyv::Archived<String>, rancor::Error>(&bytes).unwrap();
assert_eq!(archived.as_str(), "Alice");  // 零拷貝！
```

---

## 五、ArchivedBox — Box 的零拷貝版

### 源碼位置：`rkyv/src/boxed.rs`

### 記憶體布局

```rust
#[repr(transparent)]
pub struct ArchivedBox<T: ArchivePointee + ?Sized> {
    ptr: RelPtr<T>,  // 就是一個相對指標！
}
```

ArchivedBox 本質上就是一個相對指標。它的主要用途是包裝 unsized 型別：

```
ArchivedBox<str>：
┌──────────────────────────┐
│ RelPtr<str>              │
│ offset + metadata(len)   │
└──────────┬───────────────┘
           │
           ▼
┌─────────────────────┐
│ string content      │
└─────────────────────┘

ArchivedBox<[u32]>：
┌──────────────────────────┐
│ RelPtr<[u32]>            │
│ offset + metadata(len)   │
└──────────┬───────────────┘
           │
           ▼
┌────┬────┬────┬────┐
│ u32│ u32│ u32│ u32│
└────┴────┴────┴────┘
```

### 零拷貝存取

```rust
impl<T: ArchivePointee + ?Sized> ArchivedBox<T> {
    pub fn get(&self) -> &T {
        unsafe { &*self.ptr.as_ptr() }
    }
}

// Deref 讓你直接存取內部值
impl<T: ArchivePointee + ?Sized> Deref for ArchivedBox<T> {
    type Target = T;
    fn deref(&self) -> &T {
        self.get()
    }
}
```

---

## 六、ArchivedOption — Option 的零拷貝版

### 源碼位置：`rkyv/src/option.rs`

### 記憶體布局

```rust
#[repr(u8)]  // 用 u8 當 discriminant（標籤）
pub enum ArchivedOption<T> {
    None = 0,
    Some(T) = 1,
}
```

這個很直觀 — 和標準的 Option 幾乎一樣，只是用 `#[repr(u8)]` 確保布局穩定。

```
ArchivedOption<ArchivedU32>:

None 的情況：
┌──────┬────────────┐
│ 0x00 │ (padding)  │  ← 1 byte tag + 3 bytes padding = 4 bytes
└──────┴────────────┘

Some(42) 的情況：
┌──────┬────────────┐
│ 0x01 │ 42_le      │  ← 1 byte tag + 4 bytes u32
└──────┴────────────┘
```

### 方法

ArchivedOption 複製了 std Option 的所有常用方法：

```rust
impl<T> ArchivedOption<T> {
    pub fn is_some(&self) -> bool { ... }
    pub fn is_none(&self) -> bool { ... }
    pub fn as_ref(&self) -> Option<&T> { ... }
    pub fn unwrap(&self) -> &T { ... }
    pub fn unwrap_or<'a>(&'a self, def: &'a T) -> &'a T { ... }
    pub fn map<U, F: FnOnce(&T) -> U>(&self, f: F) -> Option<U> { ... }
    // ... 等等
}
```

---

## 七、ArchivedHashMap — HashMap 的零拷貝版（SwissTable）

### 源碼位置：`rkyv/src/collections/swiss_table/`

這是整個專案中最精彩的部分之一！

### SwissTable 演算法簡介

Google 在 2017 年發明的 hash table 演算法，比傳統的鏈式 hash table 快很多。Rust 標準庫的 HashMap 也用了 SwissTable（via hashbrown crate）。

核心想法：
- 每個 slot 多存一個 **control byte**（1 byte 的 hash 摘要）
- 查詢時，先用 SIMD 指令一次比對 16 個 control bytes
- 只有 control byte 匹配的 slot 才需要比對完整的 key

```
傳統 HashMap：
  hash(key) → bucket index → 比對 key → 不匹配 → 移到下一個 → 比對 key → ...
  每次比對都要讀取完整的 key（可能很大）

SwissTable：
  hash(key) → bucket index → SIMD 比對 16 個 control bytes → 只比對匹配的 1-2 個 key
  大部分 slot 只需要比對 1 byte！
```

### 記憶體布局

```rust
// rkyv/src/collections/swiss_table/table.rs
#[repr(C)]
pub struct ArchivedHashTable<T> {
    ptr: RawRelPtr,           // 指向 bucket 陣列
    len: ArchivedUsize,       // 元素數量
    cap: ArchivedUsize,       // 容量
    _phantom: PhantomData<T>,
}
```

ptr 指向的記憶體區域：

```
低位址 ─────────────────────────────────────── 高位址
┌─────────────────────────────┬──────────────────────┐
│ Buckets (Entry<K,V> 陣列)   │ Control Bytes        │
│ cap 個元素                   │ cap + MAX_GROUP 個   │
└─────────────────────────────┴──────────────────────┘
```

### Control Byte 的意義

```
每個 slot 對應一個 control byte (u8)：
- 0b1111_1111 (0xFF) = EMPTY（空的）
- 0b1000_0000 (0x80) = DELETED（已刪除）
- 0b0XXX_XXXX        = 有資料，X 是 hash 的高 7 位（h2）
```

### 查詢過程

```rust
pub fn get_with<C>(&self, hash: u64, cmp: C) -> Option<&T>
where
    C: Fn(&T) -> bool,
{
    // 1. 用 hash 的低位算出起始 bucket 位置
    let index = h1(hash) % capacity;

    // 2. 用 hash 的高 7 位做 control byte 比對
    let h2 = h2(hash);  // hash >> 57，取高 7 位

    // 3. 三角探測（triangular probing）
    let mut probe = ProbeSeq::new(index);
    loop {
        // 4. SIMD 一次載入 16 個 control bytes
        let group = Group::load(controls, probe.pos);

        // 5. 找出哪些 control bytes 和 h2 匹配
        for i in group.match_byte(h2) {
            let entry = &buckets[probe.pos + i];
            if cmp(entry) {
                return Some(entry);  // 找到了！
            }
        }

        // 6. 如果有 EMPTY slot，代表 key 不存在
        if group.match_empty().any_bit_set() {
            return None;
        }

        // 7. 繼續探測下一組
        probe.next();
    }
}
```

```rust
// Hash 分割
fn h1(hash: u64) -> u64 { hash }                // 低位：bucket 索引
fn h2(hash: u64) -> u8 { (hash >> 57) as u8 }   // 高 7 位：control byte
```

### ArchivedHashMap

```rust
// rkyv/src/collections/swiss_table/map.rs
#[repr(transparent)]
pub struct ArchivedHashMap<K, V, H = FxHasher64> {
    table: ArchivedHashTable<Entry<K, V>>,
    _phantom: PhantomData<H>,
}

struct Entry<K, V> {
    key: K,
    value: V,
}
```

### 使用範例

```rust
use std::collections::HashMap;
use rkyv::{to_bytes, access};

let mut map = HashMap::new();
map.insert("name".to_string(), 42u32);
map.insert("age".to_string(), 25);

let bytes = to_bytes::<rancor::Error>(&map).unwrap();
let archived = access::<rkyv::Archived<HashMap<String, u32>>, rancor::Error>(&bytes).unwrap();

// 零拷貝查詢！
assert_eq!(archived.get("name").unwrap(), &42);
assert_eq!(archived.get("age").unwrap(), &25);

// 迭代
for (key, value) in archived.iter() {
    println!("{}: {}", key.as_str(), value);
}
```

---

## 八、AlignedVec — 對齊的 byte 陣列

### 源碼位置：`rkyv/src/util/alloc/aligned_vec.rs`

### 為什麼需要 AlignedVec？

標準的 `Vec<u8>` 只保證 1 byte 對齊。但 rkyv 的 archived 型別可能需要 4、8 甚至 16 byte 對齊。

```
Vec<u8>：    可能在位址 0x1001 開始 → u32 讀取不對齊 → 慢或出錯！
AlignedVec： 保證在 0x1000 開始     → u32 讀取對齊 → 正常速度
```

### 記憶體布局

```rust
pub struct AlignedVec<const ALIGNMENT: usize = 16> {
    ptr: NonNull<u8>,  // 指向對齊的記憶體
    cap: usize,        // 容量
    len: usize,        // 已使用長度
}
```

### 分配策略

```rust
impl<const A: usize> AlignedVec<A> {
    /// 分配一塊對齊的記憶體
    fn alloc(cap: usize) -> NonNull<u8> {
        let layout = Layout::from_size_align(cap, A).unwrap();
        let ptr = unsafe { alloc::alloc(layout) };
        NonNull::new(ptr).unwrap()
    }

    /// 成長策略：容量加倍（最少到 8）
    fn grow_capacity_to(&self, new_cap: usize) -> usize {
        let min_cap = self.cap.max(8);
        let double_cap = self.cap.checked_mul(2).unwrap_or(new_cap);
        new_cap.max(min_cap).max(double_cap)
    }
}
```

### 使用場景

```rust
// to_bytes 的回傳值就是 AlignedVec
let bytes: AlignedVec = to_bytes::<rancor::Error>(&data).unwrap();

// 可以直接當 &[u8] 用
let slice: &[u8] = bytes.as_slice();

// 也可以自己建立
let mut vec = AlignedVec::<16>::new();
vec.extend_from_slice(&[1, 2, 3, 4]);
```

---

## 九、型別對照表

| 原始型別 | Archived 型別 | 大小 | 零拷貝方式 |
|----------|--------------|------|-----------|
| `u8` | `u8` | 1 | 直接讀 |
| `u32` | `ArchivedU32` (u32_le) | 4 | 端序轉換 |
| `f64` | `ArchivedF64` (f64_le) | 8 | 端序轉換 |
| `bool` | `bool` | 1 | 直接讀 |
| `char` | `ArchivedChar` | 4 | 端序轉換 + 驗證 |
| `String` | `ArchivedString` | 24 | inline 或 RelPtr |
| `Vec<T>` | `ArchivedVec<T>` | 12 | RelPtr + len |
| `Box<T>` | `ArchivedBox<T>` | 8+ | RelPtr |
| `Option<T>` | `ArchivedOption<T>` | 1 + T | tag + value |
| `HashMap<K,V>` | `ArchivedHashMap<K,V>` | 12 | SwissTable + RelPtr |
| `(A, B)` | `(A::Archived, B::Archived)` | A + B | 直接讀 |

---

## 十、小結

rkyv 的 archived 型別設計遵循幾個原則：

1. **`#[repr(C)]`**：確保記憶體布局跨平台一致
2. **相對指標**：用偏移量代替絕對位址
3. **端序明確**：用 `rend` crate 的端序型別
4. **固定指標寬度**：預設 32 位元，節省空間
5. **內嵌最佳化**：短字串直接放在結構裡
6. **Deref 整合**：archived 型別可以像原始型別一樣使用

下一篇會介紹序列化系統的內部結構（Writer、Allocator、Sharing）。
