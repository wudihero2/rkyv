# rkyv 核心 Trait 深入解析：Archive、Serialize、Deserialize

## 一、三大 Trait 的關係總覽

```
使用者的型別 (如 Player)
       │
       ▼
   ┌─────────┐    定義：「我的 archived 版本長什麼樣？」
   │ Archive │    關聯型別：Archived、Resolver
   └────┬────┘    方法：resolve()
        │
        ▼
  ┌───────────┐   「怎麼把依賴寫入 buffer？」
  │ Serialize │   方法：serialize() → 回傳 Resolver
  └─────┬─────┘
        │
        ▼
┌─────────────┐   「怎麼從 archived 版本還原回原始型別？」
│ Deserialize │   方法：deserialize()
└─────────────┘
```

白話文版：
1. **Archive**：「我的資料包裝後長什麼樣？」— 定義包裝後的型別
2. **Serialize**：「怎麼包裝？」— 負責把資料寫入 buffer
3. **Deserialize**：「怎麼拆包？」— 負責還原回原始型別

---

## 二、Archive Trait — 定義 archived 版本

### 源碼（`rkyv/src/traits.rs`）

```rust
pub trait Archive {
    /// Copy 最佳化：如果原始型別和 archived 型別的記憶體布局一樣，
    /// 可以直接 memcpy 而不用逐欄位處理
    const COPY_OPTIMIZATION: CopyOptimization<Self> = CopyOptimization::disable();

    /// Archived 型別：零拷貝讀取時實際使用的型別
    /// 必須實作 Portable（記憶體布局跨平台穩定）
    type Archived: Portable;

    /// Resolver 型別：序列化時收集的「書籤」資訊
    /// （記錄子物件在 buffer 中的位置）
    type Resolver;

    /// 在指定位置建構 Archived 型別
    /// - self：原始值（用來讀取原始資料）
    /// - resolver：serialize 階段收集到的位置資訊
    /// - out：要寫入的目標位址（Place 是安全的未初始化記憶體抽象）
    fn resolve(&self, resolver: Self::Resolver, out: Place<Self::Archived>);
}
```

### 舉例：u32 的 Archive 實作

```rust
// u32 直接用端序轉換
impl Archive for u32 {
    type Archived = ArchivedU32;  // 端序明確的 u32（如 u32_le）
    type Resolver = ();           // 不需要 resolver（沒有子物件）

    fn resolve(&self, _resolver: (), out: Place<Self::Archived>) {
        // 直接把值寫入目標位址（轉換端序）
        out.write(ArchivedU32::from_native(*self));
    }
}
```

### 舉例：String 的 Archive 實作

```rust
impl Archive for String {
    type Archived = ArchivedString;  // 零拷貝版的 String
    type Resolver = StringResolver;  // 記錄字串內容在 buffer 中的位置

    fn resolve(&self, resolver: Self::Resolver, out: Place<Self::Archived>) {
        // 用 resolver 中的位置資訊，設定 ArchivedString 的相對指標
        ArchivedString::resolve_from_str(self.as_str(), resolver, out);
    }
}
```

### Place 是什麼？

```rust
/// 指向未初始化記憶體的安全抽象
/// 類似 &mut MaybeUninit<T>，但有更多安全保證
pub struct Place<T: ?Sized> {
    ptr: *mut T,  // 指向要寫入的位址
    pos: usize,   // 這個位址在 buffer 中的偏移量
}
```

為什麼需要 Place？
- 在序列化時，我們要在 buffer 的特定位置「就地建構」archived 型別
- 不能用普通的 `&mut T`，因為記憶體還沒初始化
- Place 提供安全的寫入方式

---

## 三、Serialize Trait — 序列化

### 源碼

```rust
pub trait Serialize<S: Fallible + ?Sized>: Archive {
    /// 把自己的依賴寫入 serializer，回傳 Resolver
    ///
    /// S 是 serializer，泛型讓你可以用不同的 serializer
    /// （高階的有 Share 支援，低階的沒有）
    fn serialize(&self, serializer: &mut S) -> Result<Self::Resolver, S::Error>;
}
```

### 為什麼 Serialize 和 Archive 分開？

想像你在蓋房子：
- **Serialize**（施工階段）：先打地基、灌水泥、蓋牆壁 → 每個部分蓋好後記錄位置
- **Resolve**（安裝階段）：知道所有部分在哪了，把門窗（指標）裝上去

如果混在一起做，你在裝第一扇門時可能還不知道隔壁牆在哪。

### 舉例：u32 的 Serialize

```rust
impl<S: Fallible + ?Sized> Serialize<S> for u32 {
    fn serialize(&self, _serializer: &mut S) -> Result<(), S::Error> {
        // u32 沒有依賴（不需要先寫其他東西）
        // 直接回傳空的 resolver
        Ok(())
    }
}
```

### 舉例：String 的 Serialize

```rust
impl<S: Fallible + Writer<S::Error> + ?Sized> Serialize<S> for String {
    fn serialize(&self, serializer: &mut S) -> Result<StringResolver, S::Error> {
        // 1. 先把字串內容 "hello" 寫入 buffer
        // 2. 記錄寫入的位置
        // 3. 回傳 StringResolver { pos: 寫入位置 }
        ArchivedString::serialize_from_str(self.as_str(), serializer)
    }
}
```

### 序列化的完整流程

以 `to_bytes()` 為例（`rkyv/src/api/high/mod.rs`）：

```rust
pub fn to_bytes<E>(value: &impl Serialize<HighSerializer<AlignedVec, ArenaHandle<'_>, E>>)
    -> Result<AlignedVec, E>
{
    // 1. 建立 serializer（Writer + Allocator + Share）
    let mut serializer = Serializer::new(
        AlignedVec::new(),    // Writer：輸出到對齊的 byte 陣列
        arena.acquire(),      // Allocator：Arena 記憶體池
        Share::new(),         // Sharing：追蹤共享指標
    );

    // 2. 呼叫 serialize_using（定義在 api 模組）
    serialize_using(value, &mut serializer)?;

    // 3. 取出 writer（即 AlignedVec）
    Ok(serializer.into_writer())
}
```

`serialize_using` 做的事（簡化）：

```rust
fn serialize_using<T: Serialize<S>, S>(value: &T, serializer: &mut S) -> Result<(), S::Error> {
    // 步驟 1：呼叫 value.serialize() → 把所有依賴寫入 buffer → 拿到 resolver
    let resolver = value.serialize(serializer)?;

    // 步驟 2：對齊到 T::Archived 需要的對齊
    serializer.align_for::<T::Archived>()?;

    // 步驟 3：在 buffer 尾端建構 ArchivedT
    //         用 resolver 設定所有相對指標
    unsafe {
        serializer.resolve_aligned(value, resolver)?;
    }

    Ok(())
}
```

---

## 四、Deserialize Trait — 反序列化

### 源碼

```rust
/// 注意：Deserialize 是實作在 Archived 型別上的！
/// 不是 impl Deserialize for Player
/// 而是 impl Deserialize<Player> for ArchivedPlayer
pub trait Deserialize<T, D: Fallible + ?Sized> {
    fn deserialize(&self, deserializer: &mut D) -> Result<T, D::Error>;
}
```

### 舉例：ArchivedU32 的 Deserialize

```rust
impl<D: Fallible + ?Sized> Deserialize<u32, D> for ArchivedU32 {
    fn deserialize(&self, _deserializer: &mut D) -> Result<u32, D::Error> {
        // 直接轉換端序就好
        Ok(self.to_native())
    }
}
```

### 舉例：ArchivedString 的 Deserialize

```rust
impl<D: Fallible + ?Sized> Deserialize<String, D> for ArchivedString {
    fn deserialize(&self, _deserializer: &mut D) -> Result<String, D::Error> {
        // 1. 取得 &str（零拷貝，直接讀 buffer）
        // 2. 呼叫 .to_string() 複製到新的 String
        Ok(self.as_str().to_string())
    }
}
```

### 兩種「反序列化」

rkyv 有兩種讀取方式：

#### 方式一：零拷貝存取（不需要 Deserialize trait）

```rust
// 直接從 bytes 讀取 archived 型別
let archived: &ArchivedPlayer = rkyv::access::<ArchivedPlayer, Error>(&bytes)?;

// 直接用 archived 版本
println!("{}", archived.name.as_str());  // 零拷貝！不分配記憶體
println!("{}", archived.score);          // 直接讀取
```

#### 方式二：完全反序列化（需要 Deserialize trait）

```rust
// 從 bytes 還原回原始的 Player
let player: Player = rkyv::from_bytes::<Player, Error>(&bytes)?;

// 得到一個普通的 Player，完全獨立於 bytes
println!("{}", player.name);  // 這是新分配的 String
```

**什麼時候用哪個？**
- 只需要讀取 → 用零拷貝存取（快！）
- 需要修改資料或傳給不認識 Archived 的 API → 用完全反序列化

---

## 五、Portable Trait — 跨平台安全

### 源碼

```rust
/// 標記型別的記憶體布局是穩定的、跨目標平台一致的
///
/// 安全要求：
/// - struct/union 必須是 #[repr(transparent)] 或 #[repr(C)]
/// - enum 必須是 #[repr(C)]、#[repr(int)] 或 #[repr(C, int)]
/// - 不能有 interior mutability（UnsafeCell）
/// - 所有欄位也必須是 Portable
pub unsafe trait Portable {}
```

為什麼需要 Portable？

Rust 的預設 struct 布局（`#[repr(Rust)]`）在不同編譯器版本、不同平台上可能不同。但 archived 型別需要在任何地方都一樣，所以強制用 `#[repr(C)]`。

---

## 六、Unsized 型別的 Trait（進階）

### ArchiveUnsized

```rust
/// 給 unsized 型別（如 str、[T]）用的 Archive
pub trait ArchiveUnsized: Pointee {
    /// Archived 版本也可以是 unsized（如 str → str）
    type Archived: ArchivePointee + Portable + ?Sized;

    /// 取得 archived 版本的元資料（如 str 的長度）
    fn archived_metadata(&self) -> ArchivedMetadata<Self>;
}
```

### SerializeUnsized

```rust
/// 序列化 unsized 型別
pub trait SerializeUnsized<S: Fallible + ?Sized>: ArchiveUnsized {
    /// 序列化後回傳寫入的位置（不是 resolver，因為 unsized 沒有固定大小的 resolver）
    fn serialize_unsized(&self, serializer: &mut S) -> Result<usize, S::Error>;
}
```

### 為什麼要區分 Sized 和 Unsized？

- `Sized` 型別（如 `String`、`Vec<T>`）大小在編譯時就知道 → 可以有固定大小的 Resolver
- `Unsized` 型別（如 `str`、`[T]`）大小在執行時才知道 → 不能有固定大小的 Resolver，改用位置

---

## 七、源碼實戰：一個完整的例子

讓我們手動追蹤一個結構的序列化過程：

```rust
#[derive(Archive, Serialize, Deserialize)]
struct Point {
    x: f32,
    y: f32,
}
```

### derive macro 產生的程式碼（簡化）

```rust
// 1. Archived 型別（零拷貝版）
#[repr(C)]  // 固定布局！
struct ArchivedPoint {
    x: ArchivedF32,  // 端序明確的 f32
    y: ArchivedF32,
}

// 2. Resolver 型別
struct PointResolver {
    x: (),  // f32 不需要 resolver（沒有子物件）
    y: (),
}

// 3. Archive 實作
impl Archive for Point {
    type Archived = ArchivedPoint;
    type Resolver = PointResolver;

    // Copy 最佳化（如果小端序且對齊，布局就一樣）
    const COPY_OPTIMIZATION: CopyOptimization<Self> = unsafe {
        CopyOptimization::enable_if(
            size_of::<Point>() == size_of::<ArchivedPoint>()
            && offset_of!(Point, x) == offset_of!(ArchivedPoint, x)
            && offset_of!(Point, y) == offset_of!(ArchivedPoint, y)
        )
    };

    fn resolve(&self, resolver: PointResolver, out: Place<ArchivedPoint>) {
        // 在目標位置寫入 ArchivedPoint
        let x_ptr = unsafe { addr_of_mut!((*out.ptr()).x) };
        let x_out = unsafe { Place::from_field_unchecked(out, x_ptr) };
        Archive::resolve(&self.x, resolver.x, x_out);

        let y_ptr = unsafe { addr_of_mut!((*out.ptr()).y) };
        let y_out = unsafe { Place::from_field_unchecked(out, y_ptr) };
        Archive::resolve(&self.y, resolver.y, y_out);
    }
}

// 4. Serialize 實作
impl<S: Fallible + ?Sized> Serialize<S> for Point {
    fn serialize(&self, serializer: &mut S) -> Result<PointResolver, S::Error> {
        Ok(PointResolver {
            x: self.x.serialize(serializer)?,  // f32: 直接回傳 ()
            y: self.y.serialize(serializer)?,  // f32: 直接回傳 ()
        })
    }
}

// 5. Deserialize 實作
impl<D: Fallible + ?Sized> Deserialize<Point, D> for ArchivedPoint {
    fn deserialize(&self, deserializer: &mut D) -> Result<Point, D::Error> {
        Ok(Point {
            x: self.x.deserialize(deserializer)?,  // ArchivedF32 → f32
            y: self.y.deserialize(deserializer)?,
        })
    }
}
```

### 序列化過程追蹤

```
Point { x: 1.0, y: 2.0 }

步驟 1: serialize(&point, serializer)
  → serialize(&point.x, serializer) → Ok(())
  → serialize(&point.y, serializer) → Ok(())
  → 回傳 PointResolver { x: (), y: () }

步驟 2: align_for::<ArchivedPoint>()
  → 對齊到 4 bytes（f32 的對齊）

步驟 3: resolve_aligned(&point, resolver)
  → 在 buffer 寫入 ArchivedPoint { x: 1.0_le, y: 2.0_le }

Buffer:
┌────────────┬────────────┐
│ x: 1.0_le  │ y: 2.0_le  │
│ (4 bytes)  │ (4 bytes)  │
└────────────┴────────────┘
偏移: 0         4

零拷貝讀取：
let archived: &ArchivedPoint = cast(&buffer);
println!("{}", archived.x.to_native());  // 1.0
println!("{}", archived.y.to_native());  // 2.0
```

---

## 八、帶有 String 的結構追蹤

```rust
#[derive(Archive, Serialize, Deserialize)]
struct Player {
    name: String,
    score: u32,
}

let player = Player { name: "Alice".into(), score: 100 };
```

### 序列化過程

```
步驟 1: serialize(&player, serializer)
  → serialize(&player.name, serializer)
      → 把 "Alice" 的 5 個 bytes 寫入 buffer
      → 回傳 StringResolver { pos: 0 }
  → serialize(&player.score, serializer)
      → 回傳 ()
  → 回傳 PlayerResolver { name: StringResolver { pos: 0 }, score: () }

步驟 2: align_for::<ArchivedPlayer>()
  → 對齊到 4 bytes

步驟 3: resolve_aligned(&player, resolver)
  → 在 buffer 寫入 ArchivedPlayer
  → name 欄位的 ArchivedString：
      - 因為 "Alice" 只有 5 bytes ≤ 24 bytes
      - 使用內嵌模式：直接把 "Alice" 放在結構體裡
  → score 欄位：寫入 100_le

Buffer:
┌───────────────────────────────────────────┬─────────────┐
│ ArchivedString (24 bytes)                 │ score (4b)  │
│ [inline: "Alice\0\0\0\0\0\0..." 或       │ 100_le      │
│  out-of-line: offset + len 指向前面的字元]│             │
└───────────────────────────────────────────┴─────────────┘
```

如果名字是一個很長的字串（> 24 bytes），buffer 會是：

```
偏移: 0                    30          54          58
┌─────────────────────────┬───────────┬───────────┬───────────┐
│ "A very long name..."   │ ArchStr   │ padding   │ score     │
│ 30 bytes (字串內容)      │ offset=-30│           │ 100_le    │
│                         │ len=30    │           │           │
└─────────────────────────┴──↑────────┴───────────┴───────────┘
                             │
                     相對指標指向字串內容
```

---

## 九、Fallible 和錯誤處理

```rust
/// rkyv 使用 rancor crate 的 Fallible trait 做錯誤處理
pub trait Fallible {
    type Error;  // 每個 serializer/deserializer 定義自己的錯誤型別
}
```

rkyv 提供兩種錯誤策略：
- `rancor::Error`：全功能錯誤（會分配記憶體，需要 `alloc`）
- `rancor::Failure`：輕量錯誤（不分配記憶體，適合 `no_std`）

---

## 十、小結

| Trait | 問題 | 實作在 | 回傳 |
|-------|------|--------|------|
| `Archive` | 「archived 版長什麼樣？」 | 原始型別 | 定義 `Archived` 和 `Resolver` 關聯型別 |
| `Serialize` | 「怎麼寫入 buffer？」 | 原始型別 | `Result<Resolver, Error>` |
| `Deserialize` | 「怎麼還原？」 | Archived 型別 | `Result<原始型別, Error>` |
| `Portable` | 「布局穩定嗎？」 | Archived 型別 | 標記型 trait |

下一篇會介紹 ArchivedVec、ArchivedString、ArchivedHashMap 等 archived 型別的內部結構。
