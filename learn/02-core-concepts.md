# rkyv 核心概念：為什麼快？硬體與軟體原理

## 一、先搞懂「序列化」在幹嘛

想像你有一個 Rust struct：

```rust
struct Player {
    name: String,    // "Alice" → 在 heap 上，String 內部有指標指向 heap
    score: u32,      // 100 → 直接存在 stack 上
    items: Vec<u32>, // [1, 2, 3] → 在 heap 上，Vec 內部有指標
}
```

在記憶體中，這個 struct 長這樣：

```
Stack:                    Heap:
┌──────────────┐         ┌───────────────┐
│ name.ptr ────┼────────→│ A l i c e     │
│ name.len: 5  │         └───────────────┘
│ name.cap: 5  │
│ score: 100   │         ┌───────────────┐
│ items.ptr ───┼────────→│ 1 │ 2 │ 3 │   │
│ items.len: 3 │         └───────────────┘
│ items.cap: 3 │
└──────────────┘
```

問題來了：**指標（ptr）是絕對位址！**如果你直接把 stack 上的 bytes 複製到檔案裡，那些指標指到的 heap 位址在另一台電腦上根本不存在。

所以傳統序列化要做的事：
1. 跟著指標走到 heap，把「Alice」的字元讀出來
2. 用某種格式（JSON、protobuf）把它編碼
3. 寫入檔案

反序列化（讀取）時：
1. 解析格式，找到「Alice」的字元
2. 分配一塊新的 heap 記憶體
3. 把「Alice」複製進去
4. 建立新的 String，把指標指向這塊記憶體

**這就是慢的原因**：每個欄位都要解析、分配、複製。資料量越大，越慢。

---

## 二、零拷貝反序列化的魔法

### rkyv 的核心想法

> 如果我把資料打包成「打包完就可以直接當記憶體用」的格式，那讀取的時候就不用解包了！

rkyv 做的事情是：

```
序列化時：把資料打包成一種特殊的 bytes 格式
反序列化時：直接把 bytes 當作記憶體中的資料結構來讀取（cast 指標就好）
```

### 類比

- **JSON/protobuf**：像是收到一封信，你要一個字一個字讀，翻譯成中文，抄在筆記本上
- **rkyv**：像是收到一本已經印好的中文書，翻開就能看

### 具體怎麼做？

rkyv 把上面的 `Player` 打包成這樣（簡化）：

```
Buffer（一塊連續的 bytes）：
偏移量:    0        5        9        21       29
          ┌────────┬────────┬────────┬────────┬─────────────┐
bytes:    │ Alice  │ 1,2,3  │StrRepr │ 100    │ VecRepr     │
          │ 5bytes │ 12byte │ 8bytes │ 4bytes │ 8bytes      │
          │(葉子)  │(葉子)  │ptr+len │score   │ptr+len      │
          └────────┴────────┴────────┴────────┴─────────────┘
                  ↑                    ↑
                  │         ┌──────────┘
            StrRepr 的      VecRepr 的
            相對指標指向這   相對指標指向這
```

重點：
1. 所有資料都在**同一塊連續記憶體**裡
2. 不用**絕對指標**，用**相對指標**（偏移量）
3. 根物件（Player）在 buffer 的**最尾端**
4. 葉子資料（"Alice"、[1,2,3]）在 buffer 的**前端**

讀取時，只要：
```rust
let bytes: &[u8] = read_from_file();
let archived: &ArchivedPlayer = rkyv::access::<ArchivedPlayer, Error>(bytes)?;
// 直接用！
println!("{}", archived.name.as_str()); // "Alice"
println!("{}", archived.score);          // 100
```

**不需要**：分配記憶體、解析格式、複製資料。O(1) 完成！

---

## 三、相對指標（Relative Pointer）— 最關鍵的技術

### 為什麼不能用普通指標？

```
普通指標：
pointer = 0x7fff1234  ← 「去記憶體位址 0x7fff1234 找資料」

問題：
- 這個位址只在這台電腦、這次程式執行時有效
- 存到檔案後再載入，作業系統會把資料放在不同位址（ASLR）
- 傳到另一台電腦，更是完全不同的記憶體布局
```

### 相對指標的解法

```
相對指標：
offset = -42  ← 「從我自己的位置往前 42 個 bytes 找資料」

優點：
- 不管整塊資料被放在記憶體的哪裡，相對距離不會變
- 可以直接 mmap（記憶體映射）檔案，不用修改任何指標
- 完全可移植
```

### 源碼解析：`rkyv/src/rel_ptr.rs`

```rust
/// 最底層的相對指標
#[repr(transparent)]
pub struct RawRelPtr<O> {
    offset: O,             // O 可以是 i8, i16, ArchivedI32, ArchivedI64 等
    _phantom: PhantomPinned, // 防止被 move（move 了相對距離就錯了！）
}
```

計算目標位址的方法：

```rust
impl<O: Offset> RawRelPtr<O> {
    /// 取得自己的基底位址
    pub unsafe fn base_raw(this: *mut Self) -> *mut u8 {
        // 就是自己的位址
        this.cast::<u8>()
    }

    /// 計算指向的目標位址
    pub unsafe fn as_ptr_raw(this: *mut Self) -> *mut () {
        let base = Self::base_raw(this);
        let offset = Self::offset_raw(this);
        // 目標 = 自己的位址 + 偏移量
        base.offset(offset).cast::<()>()
    }
}
```

白話文：
```
我在記憶體位址 100
我的 offset 是 -42
目標在哪？100 + (-42) = 58！
```

### 帶有型別資訊的相對指標

```rust
/// 有型別資訊的相對指標，支援 unsized type
#[repr(C)]
pub struct RelPtr<T: ArchivePointee + ?Sized, O> {
    raw_ptr: RawRelPtr<O>,          // 相對偏移量
    metadata: T::ArchivedMetadata,  // 型別元資料（如 slice 的長度）
    _phantom: PhantomData<T>,
}
```

為什麼需要 metadata？

- 如果 T 是 `[u32]`（slice），光知道位址不夠，還需要知道長度
- 如果 T 是 `dyn Trait`（trait object），需要 vtable 指標
- metadata 就是儲存這些額外資訊的地方

---

## 四、為什麼效能好？硬體原理

### 1. CPU 快取（Cache）友善

現代 CPU 有多層快取：

```
CPU Register → L1 Cache (1ns) → L2 Cache (3ns) → L3 Cache (10ns) → RAM (100ns)
```

每次 CPU 從 RAM 讀資料，它不會只讀你要的 4 bytes，而是一口氣讀一個 **cache line**（通常 64 bytes）。

**傳統反序列化的問題**：
```
JSON 字串在位址 A
分配 String 在位址 B（可能離 A 很遠）
複製到 B
再去讀 B → cache miss！

解析下一個欄位 → 又是一堆分散的記憶體分配
→ 記憶體碎片化 → 大量 cache miss → 慢！
```

**rkyv 的優勢**：
```
所有資料在同一塊連續 buffer 裡
CPU 讀第一個欄位時，附近的欄位也一起進了 cache
→ 空間局部性（spatial locality）極佳
→ cache hit 率高 → 快！
```

### 2. 記憶體對齊（Alignment）

CPU 存取記憶體有「自然對齊」的需求：

```
4-byte 的 u32 最好放在 4 的倍數的位址上

對齊的存取：    位址 0x100 讀 4 bytes → 一次完成
不對齊的存取：  位址 0x101 讀 4 bytes → CPU 要讀兩個 word 再拼起來，慢 2 倍！
```

rkyv 在序列化時會自動處理對齊：

```rust
// rkyv/src/ser/writer/mod.rs

/// WriterExt trait 提供對齊功能
pub trait WriterExt<E>: Writer<E> {
    /// 填充 padding bytes 直到對齊
    fn align(&mut self, align: usize) -> Result<usize, E> {
        let mask = align - 1;
        let pad = match self.pos() & mask {
            0 => 0,
            x => align - x,
        };
        self.pad(pad)?;
        Ok(self.pos())
    }

    /// 為特定型別對齊
    fn align_for<T>(&mut self) -> Result<usize, E> {
        self.align(align_of::<T>())
    }
}
```

然後讀取時用 `AlignedVec`（預設 16 bytes 對齊）確保 buffer 的起始位址也是對齊的。

### 3. 零記憶體分配

傳統反序列化：
```
每個 String → 1 次 heap 分配
每個 Vec → 1 次 heap 分配
每個 Box → 1 次 heap 分配
N 個欄位 → N 次 malloc → 慢！
```

rkyv 的讀取：
```
整塊 buffer → 0 次分配
直接讀取 buffer 中的資料
→ 沒有分配 = 沒有分配器的鎖爭用 = 快！
```

### 4. 分支預測友善

```rust
// 傳統反序列化（很多條件判斷）
match format {
    JSON => parse_json(),    // 每個欄位都要判斷型別
    Binary => parse_binary(),
}
match field_type {
    String => allocate_string(),
    Int => parse_int(),
    // ...
}

// rkyv（幾乎沒有條件判斷）
let archived = cast_pointer(bytes);  // 一步到位
```

### 5. SIMD 友善（以 HashMap 為例）

rkyv 的 `ArchivedHashMap` 使用 SwissTable 演算法，它的 control bytes 可以用 SIMD 指令一次比對 16 個 slot：

```
傳統 HashMap 查詢：一個一個 slot 比對 → N 次比較
SwissTable 查詢：SIMD 一次比對 16 個 → N/16 次比較
```

---

## 五、為什麼效能好？軟體原理

### 1. 深度優先、逆序排列

rkyv 把資料由「葉子到根」排列：

```rust
struct Outer {
    inner: Inner,
    name: String,
}
struct Inner {
    value: u32,
}
```

序列化時的 buffer 排列：
```
低位址 ←───────────────────────────── 高位址
[String 的字元] [Inner] [Outer]
 ↑ 葉子                  ↑ 根（在最後面）
```

為什麼？
- 序列化時要先知道子物件在哪（它的位置），才能設定父物件的相對指標
- 所以子物件先寫，父物件後寫
- 根物件永遠在 buffer 最後面
- 讀取時從最後面開始：`&bytes[bytes.len() - size_of::<ArchivedOuter>()]`

### 2. Resolver 模式（兩階段序列化）

```rust
// 第一階段：Serialize — 寫入依賴的資料，收集位置資訊
fn serialize(&self, serializer: &mut S) -> Result<Self::Resolver, S::Error>;

// 第二階段：Resolve — 用收集到的位置資訊，寫入最終的 archived 結構
fn resolve(&self, resolver: Self::Resolver, out: Place<Self::Archived>);
```

為什麼要分兩步？

以 `(String, String)` 為例：

```
步驟 1：serialize 第一個 String → 字元 "hello" 寫入 buffer → 記錄位置 pos1
步驟 2：serialize 第二個 String → 字元 "world" 寫入 buffer → 記錄位置 pos2
步驟 3：resolve 整個 tuple → 用 pos1, pos2 設定兩個相對指標
```

如果不分兩步，你在寫第一個 String 的 ArchivedString 結構時，還不知道第二個 String 的字元要放在哪裡，布局就會亂掉。

### 3. Copy 最佳化

如果原始型別和 archived 型別的記憶體布局**完全一樣**，rkyv 可以直接 `memcpy`，不用逐欄位處理：

```rust
// 在 derive macro 產生的程式碼中
const COPY_OPTIMIZATION: CopyOptimization<Self> = unsafe {
    CopyOptimization::enable_if(
        // 檢查 size 和每個欄位的 offset 是否一致
        size_of::<MyStruct>() == size_of::<ArchivedMyStruct>()
        && offset_of!(MyStruct, field1) == offset_of!(ArchivedMyStruct, field1)
        && offset_of!(MyStruct, field2) == offset_of!(ArchivedMyStruct, field2)
    )
};
```

這對於大量原始型別（如 `[u32; 1000]`）的序列化特別有效 — 直接 memcpy 1000 個 u32，不用一個一個處理。

### 4. 內嵌短字串最佳化（Small String Optimization）

`ArchivedString` 對短字串（≤ 24 bytes）直接內嵌：

```
短字串 "hi"：
┌────────────────────────┐
│ h i \0 ... (24 bytes)  │  ← 整個字串就在這裡，不需要額外的指標！
└────────────────────────┘

長字串 "a very long string..."：
┌──────────┬─────────────┐     ┌──────────────────────┐
│ len+flag │ offset ─────┼────→│ a very long string...│
└──────────┴─────────────┘     └──────────────────────┘
```

這減少了一次指標跳轉，對快取更友善。

---

## 六、效能比較的實際數據

根據 rkyv 的 benchmark（在 `rkyv/benches/` 下），在 Minecraft 存檔資料的測試中：

| 操作 | rkyv | serde + bincode |
|------|------|-----------------|
| 序列化 | 快 | 差不多 |
| 反序列化 | **極快**（幾乎 0 時間） | 慢很多 |
| 記憶體使用 | 只需要 buffer | buffer + 所有堆分配的物件 |

反序列化的速度差異可以是 **10 倍到 100 倍**，因為 rkyv 根本不需要「反序列化」— 它只是讀取 buffer。

---

## 七、總結

rkyv 快的原因可以歸結為：

| 原理 | 說明 |
|------|------|
| **零拷貝** | 不需要複製資料，直接讀取 buffer |
| **零分配** | 不需要 heap 分配 |
| **相對指標** | 不依賴絕對位址，buffer 可以放在任何位置 |
| **記憶體對齊** | CPU 可以高效存取對齊的資料 |
| **快取友善** | 連續記憶體 = 高 cache hit 率 |
| **Copy 最佳化** | 布局一致時直接 memcpy |
| **SSO** | 短字串內嵌，避免指標跳轉 |
| **SwissTable** | SIMD 加速的 HashMap 查詢 |

下一篇會深入三大核心 trait 的原始碼。
