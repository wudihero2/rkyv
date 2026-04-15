# rkyv Derive Macros：自動產生程式碼的魔法

## 一、什麼是 Derive Macro？

在 Rust 中，`#[derive(...)]` 讓編譯器在**編譯時**自動幫你產生程式碼。

```rust
#[derive(Archive, Serialize, Deserialize)]
struct Player {
    name: String,
    score: u32,
}
```

這一行 `#[derive(Archive, Serialize, Deserialize)]` 會觸發 rkyv_derive crate 裡的巨集，自動產生大約 100+ 行的程式碼。包括：

1. `ArchivedPlayer` 結構體（零拷貝版本）
2. `PlayerResolver` 結構體（書籤資訊）
3. `impl Archive for Player`（定義 archived 版本）
4. `impl Serialize<S> for Player`（序列化邏輯）
5. `impl Deserialize<Player, D> for ArchivedPlayer`（反序列化邏輯）
6. `unsafe impl Portable for ArchivedPlayer`（布局穩定標記）

---

## 二、Derive Macro 的入口點

### 源碼位置：`rkyv_derive/src/lib.rs`

```rust
/// #[derive(Archive)] 的入口
#[proc_macro_derive(Archive, attributes(rkyv))]
pub fn derive_archive(input: TokenStream) -> TokenStream {
    let mut input = parse_macro_input!(input as DeriveInput);
    // 處理 serde 相容性
    serde::receiver::replace_receiver(&mut input);
    match archive::derive(&mut input) {
        Ok(result) => result.into(),
        Err(e) => e.to_compile_error().into(),
    }
}

/// #[derive(Serialize)] 的入口
#[proc_macro_derive(Serialize, attributes(rkyv))]
pub fn derive_serialize(input: TokenStream) -> TokenStream { /* 類似 */ }

/// #[derive(Deserialize)] 的入口
#[proc_macro_derive(Deserialize, attributes(rkyv))]
pub fn derive_deserialize(input: TokenStream) -> TokenStream { /* 類似 */ }
```

流程：
1. Rust 編譯器把你的 struct/enum 解析成 `DeriveInput` AST
2. rkyv_derive 讀取 AST 和 `#[rkyv(...)]` 屬性
3. 根據 struct/enum 的欄位，產生對應的程式碼
4. 回傳 `TokenStream`（程式碼文字），編譯器把它加到你的程式裡

---

## 三、#[rkyv(...)] 屬性

### 源碼位置：`rkyv_derive/src/attributes.rs`

你可以用 `#[rkyv(...)]` 來自訂行為：

### 型別層級的屬性

```rust
#[derive(Archive, Serialize, Deserialize)]
#[rkyv(
    // 比較操作：讓 ArchivedPlayer == Player 可以直接比
    compare(PartialEq, PartialOrd),

    // 幫 ArchivedPlayer 加上額外的 derive
    derive(Debug, Clone),

    // 自訂 archived 型別名稱（預設是 "Archived" + 型別名）
    archived = MyArchivedPlayer,

    // 自訂 resolver 名稱（預設是型別名 + "Resolver"）
    resolver = MyPlayerResolver,

    // 使用自訂的 rkyv 路徑（在 re-export 時有用）
    crate = my_rkyv,

    // bytecheck 驗證的設定
    bytecheck(
        bounds(__C: rkyv::validation::ArchiveContext),
    ),
)]
struct Player {
    name: String,
    score: u32,
}
```

### 欄位層級的屬性

```rust
#[derive(Archive, Serialize, Deserialize)]
struct Config {
    // 用 wrapper 型別自訂序列化方式
    #[rkyv(with = AsBox)]
    data: Vec<u8>,

    // 跳過自動生成的 trait bound（避免遞迴型別的問題）
    #[rkyv(omit_bounds)]
    next: Option<Box<Config>>,

    // Niche 最佳化（壓縮記憶體）
    #[rkyv(niche)]
    optional: Option<NonZeroU32>,
}
```

### 屬性解析的源碼

```rust
// rkyv_derive/src/attributes.rs
pub struct Attributes {
    pub as_type: Option<Type>,         // #[rkyv(as = ...)]
    pub archived: Option<Ident>,       // #[rkyv(archived = ...)]
    pub resolver: Option<Ident>,       // #[rkyv(resolver = ...)]
    pub remote: Option<Path>,          // #[rkyv(remote = ...)]
    pub metas: Vec<Meta>,              // #[rkyv(derive(...))]
    pub compares: Option<...>,         // #[rkyv(compare(...))]
    pub archive_bounds: Option<...>,   // #[rkyv(archive_bounds(...))]
    pub serialize_bounds: Option<...>, // #[rkyv(serialize_bounds(...))]
    pub deserialize_bounds: Option<...>,
    pub bytecheck: Option<TokenStream>,
    pub crate_path: Option<Path>,
}

pub struct FieldAttributes {
    pub with: Option<Type>,            // #[rkyv(with = ...)]
    pub omit_bounds: Option<Path>,     // #[rkyv(omit_bounds)]
    pub getter: Option<Path>,          // #[rkyv(getter = ...)]
    pub niches: Vec<Niche>,            // #[rkyv(niche)]
}
```

---

## 四、Archive Derive — 產生什麼程式碼？

### 源碼位置：`rkyv_derive/src/archive.rs`（呼叫 `struct.rs` 或 `enum.rs`）

### 輸入

```rust
#[derive(Archive)]
struct Player {
    name: String,
    score: u32,
}
```

### 產生的程式碼（簡化版）

```rust
// ==========================================
// 1. Archived 型別
// ==========================================
#[automatically_derived]
#[repr(C)]  // ← 固定記憶體布局！
pub struct ArchivedPlayer {
    pub name: <String as Archive>::Archived,   // = ArchivedString
    pub score: <u32 as Archive>::Archived,     // = ArchivedU32
}

// ==========================================
// 2. Resolver 型別
// ==========================================
#[automatically_derived]
pub struct PlayerResolver {
    name: <String as Archive>::Resolver,   // = StringResolver
    score: <u32 as Archive>::Resolver,     // = ()
}

// ==========================================
// 3. Archive trait 實作
// ==========================================
impl Archive for Player {
    type Archived = ArchivedPlayer;
    type Resolver = PlayerResolver;

    // Copy 最佳化（如果布局一致可以直接 memcpy）
    const COPY_OPTIMIZATION: CopyOptimization<Self> = unsafe {
        CopyOptimization::enable_if(
            core::mem::size_of::<Player>() == core::mem::size_of::<ArchivedPlayer>()
            && core::mem::offset_of!(Player, name) == core::mem::offset_of!(ArchivedPlayer, name)
            && core::mem::offset_of!(Player, score) == core::mem::offset_of!(ArchivedPlayer, score)
        )
    };

    fn resolve(&self, resolver: Self::Resolver, out: Place<Self::Archived>) {
        // 逐欄位 resolve
        let field_ptr = unsafe { core::ptr::addr_of_mut!((*out.ptr()).name) };
        let field_out = unsafe { Place::from_field_unchecked(out, field_ptr) };
        Archive::resolve(&self.name, resolver.name, field_out);

        let field_ptr = unsafe { core::ptr::addr_of_mut!((*out.ptr()).score) };
        let field_out = unsafe { Place::from_field_unchecked(out, field_ptr) };
        Archive::resolve(&self.score, resolver.score, field_out);
    }
}

// ==========================================
// 4. Portable 標記
// ==========================================
unsafe impl Portable for ArchivedPlayer
where
    <String as Archive>::Archived: Portable,
    <u32 as Archive>::Archived: Portable,
{}
```

### 源碼中的欄位處理邏輯

```rust
// rkyv_derive/src/archive/struct.rs（簡化）

fn generate_archived_type(fields: &Fields) -> TokenStream {
    let archived_fields = fields.iter().map(|field| {
        let field_attrs = FieldAttributes::parse(field)?;

        // 如果有 #[rkyv(with = Wrapper)]，用 wrapper 的 archived 型別
        let ty = if let Some(with) = &field_attrs.with {
            quote! { <#with as rkyv::with::ArchiveWith<#original_ty>>::Archived }
        } else {
            // 否則用原始型別的 Archived
            quote! { <#original_ty as rkyv::Archive>::Archived }
        };

        quote! {
            pub #field_name: #ty,
        }
    });

    quote! {
        #[repr(C)]
        pub struct #archived_name {
            #(#archived_fields)*
        }
    }
}
```

---

## 五、Serialize Derive

### 源碼位置：`rkyv_derive/src/serialize.rs`

### 產生的程式碼

```rust
impl<__S: rkyv::rancor::Fallible + ?Sized> Serialize<__S> for Player
where
    String: Serialize<__S>,
    u32: Serialize<__S>,
{
    fn serialize(&self, serializer: &mut __S) -> Result<PlayerResolver, __S::Error> {
        Ok(PlayerResolver {
            name: Serialize::serialize(&self.name, serializer)?,
            score: Serialize::serialize(&self.score, serializer)?,
        })
    }
}
```

白話文：
- 泛型 `__S` 代表任何 serializer
- 每個欄位都呼叫自己的 `serialize`
- 收集所有 resolver 組合成 `PlayerResolver`

### 源碼中的產生邏輯

```rust
// rkyv_derive/src/serialize.rs（簡化）

fn generate_serialize_body(fields: &Fields) -> TokenStream {
    let field_serializations = fields.iter().map(|field| {
        let field_attrs = FieldAttributes::parse(field)?;

        // 如果有 wrapper
        let serialize = if let Some(with) = &field_attrs.with {
            quote! {
                <#with as rkyv::with::SerializeWith<#ty, __S>>::serialize_with(
                    &self.#name, serializer
                )
            }
        } else {
            quote! {
                Serialize::serialize(&self.#name, serializer)
            }
        };

        quote! { #name: #serialize? }
    });

    quote! {
        Ok(#resolver_name {
            #(#field_serializations,)*
        })
    }
}
```

---

## 六、Deserialize Derive

### 源碼位置：`rkyv_derive/src/deserialize.rs`

### 產生的程式碼

```rust
impl<__D: rkyv::rancor::Fallible + ?Sized> Deserialize<Player, __D> for ArchivedPlayer
where
    ArchivedString: Deserialize<String, __D>,
    ArchivedU32: Deserialize<u32, __D>,
{
    fn deserialize(&self, deserializer: &mut __D) -> Result<Player, __D::Error> {
        Ok(Player {
            name: Deserialize::deserialize(&self.name, deserializer)?,
            score: Deserialize::deserialize(&self.score, deserializer)?,
        })
    }
}
```

注意：`Deserialize` 是實作在 `ArchivedPlayer` 上的（不是 `Player`）！
因為是「從 archived 版本還原」。

---

## 七、Enum 的特殊處理

### 源碼位置：`rkyv_derive/src/archive/enum.rs`

Enum 比 struct 複雜，因為需要處理 discriminant（標籤）。

### 輸入

```rust
#[derive(Archive, Serialize, Deserialize)]
enum Shape {
    Circle(f32),
    Rectangle { width: f32, height: f32 },
    Point,
}
```

### 產生的程式碼（簡化）

```rust
// Archived 版本
#[repr(u8)]  // ← 用最小的整數型別！
pub enum ArchivedShape {
    Circle(ArchivedF32),
    Rectangle {
        width: ArchivedF32,
        height: ArchivedF32,
    },
    Point,
}

// 每個 variant 有一個內部 struct（用於精確的記憶體布局控制）
#[repr(C)]
struct ArchivedShapeCircle {
    __tag: u8,        // discriminant
    circle: ArchivedF32,
}

#[repr(C)]
struct ArchivedShapeRectangle {
    __tag: u8,
    width: ArchivedF32,
    height: ArchivedF32,
}

// Resolver
enum ShapeResolver {
    Circle(<f32 as Archive>::Resolver),
    Rectangle {
        width: <f32 as Archive>::Resolver,
        height: <f32 as Archive>::Resolver,
    },
    Point,
}

// Archive 實作
impl Archive for Shape {
    type Archived = ArchivedShape;
    type Resolver = ShapeResolver;

    fn resolve(&self, resolver: Self::Resolver, out: Place<Self::Archived>) {
        match resolver {
            ShapeResolver::Circle(inner) => {
                match self {
                    Shape::Circle(radius) => {
                        // 寫入 tag
                        let out = unsafe { out.cast_unchecked::<ArchivedShapeCircle>() };
                        unsafe { (*out.ptr()).__tag = 0; }  // Circle = 0
                        // 寫入 radius
                        Archive::resolve(radius, inner, /* field out */);
                    }
                    _ => panic!("resolver 和原始值不匹配！")
                }
            }
            // ... 其他 variant
        }
    }
}
```

### Discriminant 選擇

```rust
// rkyv_derive/src/archive/enum.rs

// 根據 variant 數量選擇最小的整數型別
fn discriminant_type(variant_count: usize) -> TokenStream {
    if variant_count <= u8::MAX as usize + 1 {
        quote! { u8 }
    } else if variant_count <= u16::MAX as usize + 1 {
        quote! { u16 }
    } else if variant_count <= u32::MAX as usize + 1 {
        quote! { u32 }
    } else {
        quote! { u64 }
    }
}
```

---

## 八、with Wrapper 的工作原理

`#[rkyv(with = Wrapper)]` 讓你自訂某個欄位的序列化方式。

### 三個 trait

```rust
// rkyv/src/with.rs

/// 自訂 Archive 行為
pub trait ArchiveWith<F: ?Sized> {
    type Archived: Portable;
    type Resolver;
    fn resolve_with(field: &F, resolver: Self::Resolver, out: Place<Self::Archived>);
}

/// 自訂 Serialize 行為
pub trait SerializeWith<F: ?Sized, S: Fallible + ?Sized> {
    fn serialize_with(field: &F, serializer: &mut S) -> Result<Self::Resolver, S::Error>;
}

/// 自訂 Deserialize 行為
pub trait DeserializeWith<F: ?Sized, T, D: Fallible + ?Sized> {
    fn deserialize_with(field: &F, deserializer: &mut D) -> Result<T, D::Error>;
}
```

### 使用範例

```rust
use rkyv::with::AsBox;

#[derive(Archive, Serialize, Deserialize)]
struct Document {
    // Vec<u8> 通常是 ArchivedVec<u8>
    // 但用 AsBox 會把它包成 ArchivedBox<[u8]>
    // 這樣可以做 backward compatibility（版本相容）
    #[rkyv(with = AsBox)]
    data: Vec<u8>,
}
```

### Derive Macro 怎麼處理 with

```rust
// rkyv_derive/src/attributes.rs

impl FieldAttributes {
    // 取得 archived 型別
    pub fn archived(&self, rkyv_path: &Path, field: &Field) -> TokenStream {
        if let Some(with) = &self.with {
            // 有 wrapper → 用 wrapper 的 Archived
            quote! { <#with as #rkyv_path::with::ArchiveWith<#ty>>::Archived }
        } else {
            // 沒有 → 用原始型別的 Archived
            quote! { <#ty as #rkyv_path::Archive>::Archived }
        }
    }

    // 取得序列化方法
    pub fn serialize(&self, rkyv_path: &Path, field: &Field) -> TokenStream {
        if let Some(with) = &self.with {
            quote! { <#with as #rkyv_path::with::SerializeWith<#ty, __S>>::serialize_with }
        } else {
            quote! { <#ty as #rkyv_path::Serialize<__S>>::serialize }
        }
    }
}
```

---

## 九、Remote Derive（遠端 derive）

如果你想序列化一個**不是你定義的型別**（來自外部 crate），可以用 remote derive：

```rust
// 外部 crate 定義了這個型別
// pub struct Point { pub x: f32, pub y: f32 }

// 你的程式碼：
#[derive(Archive, Serialize, Deserialize)]
#[rkyv(remote = external_crate::Point)]
struct PointDef {
    x: f32,
    y: f32,
}

// 現在 PointDef 可以當作 external_crate::Point 的代理來序列化
```

---

## 十、自動生成的 Trait Bound

Derive macro 會自動為每個欄位加上 trait bound：

```rust
// 原始碼
#[derive(Archive)]
struct Container<T> {
    value: T,
}

// 產生的程式碼會加上 T: Archive bound
impl<T> Archive for Container<T>
where
    T: Archive,  // ← 自動加的！
{
    type Archived = ArchivedContainer<T::Archived>;
    // ...
}
```

如果有遞迴型別，可以用 `#[rkyv(omit_bounds)]` 跳過：

```rust
#[derive(Archive)]
struct TreeNode {
    value: i32,
    #[rkyv(omit_bounds)]  // 不加 Box<TreeNode>: Archive bound
    children: Vec<Box<TreeNode>>,
}
```

---

## 十一、小結

Derive macro 的工作可以這樣理解：

```
你寫的：                           Macro 自動產生的：
┌─────────────────────┐           ┌──────────────────────────────────┐
│ #[derive(Archive)]  │           │ #[repr(C)]                      │
│ struct Player {     │  ──────→  │ struct ArchivedPlayer { ... }    │
│   name: String,     │           │ struct PlayerResolver { ... }    │
│   score: u32,       │           │ impl Archive for Player { ... }  │
│ }                   │           │ impl Portable for ArchivedPlayer │
└─────────────────────┘           └──────────────────────────────────┘

┌─────────────────────────┐       ┌──────────────────────────────────┐
│ #[derive(Serialize)]    │       │ impl Serialize<S> for Player {   │
│ struct Player { ... }   │ ───→  │   fn serialize(...) { ... }      │
│                         │       │ }                                │
└─────────────────────────┘       └──────────────────────────────────┘

┌─────────────────────────┐       ┌────────────────────────────────────────┐
│ #[derive(Deserialize)]  │       │ impl Deserialize<Player, D>            │
│ struct Player { ... }   │ ───→  │   for ArchivedPlayer {                 │
│                         │       │   fn deserialize(...) { ... }          │
│                         │       │ }                                      │
└─────────────────────────┘       └────────────────────────────────────────┘
```

你只需要寫一行 `#[derive(Archive, Serialize, Deserialize)]`，macro 會自動處理所有繁瑣的實作細節！

下一篇（最後一篇）是總結，把所有東西串起來，並教你如何加入 debug logging。
