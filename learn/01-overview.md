# rkyv 專案總覽：資料夾與檔案結構

## 這個專案到底在幹嘛？

rkyv（唸作 "archive"）是一個 Rust 的 **零拷貝反序列化** 框架。

白話文：當你要把資料存到檔案或透過網路傳送時，你需要把記憶體中的資料「打包」成一串 bytes（序列化），收到之後再「解包」回原本的資料結構（反序列化）。

**傳統做法**（像 JSON、protobuf）：
```
記憶體資料 → 打包成 bytes → 傳送 → 解包回記憶體資料
                                      ^^^^^^^^^^^^^^^^
                                      這一步很慢！要一個一個欄位讀、分配記憶體、建立物件
```

**rkyv 的做法**：
```
記憶體資料 → 打包成 bytes → 傳送 → 直接讀！不用解包！
                                    ^^^^^^^^^^^^^^^^
                                    因為 bytes 的排列方式就是記憶體中的樣子
```

舉個生活例子：
- 傳統做法像是收到一個 IKEA 家具包裹，你要拆開、看說明書、一個一個零件組裝
- rkyv 像是收到一個**已經組好的家具**，搬進家裡就能直接用

---

## 頂層資料夾結構

```
rkyv/
├── rkyv/                  ← 🔥 主要的核心程式庫（最重要！）
├── rkyv_derive/           ← 🔥 巨集（幫你自動產生程式碼的工具）
├── rkyv_dyn/              ← trait object 序列化支援（進階功能）
├── rkyv_dyn_derive/       ← rkyv_dyn 的巨集
├── rkyv_dyn_test/         ← rkyv_dyn 的測試
├── benchlib/              ← 效能測試用的工具庫
├── book_src/              ← 官方文件的原始碼（mdBook 格式）
├── media/                 ← logo 圖片
├── .cargo/                ← Cargo 設定
├── .github/               ← GitHub CI/CD 工作流程
├── .vscode/               ← VS Code 編輯器設定
├── target/                ← 編譯產出（不用看）
├── Cargo.toml             ← 工作空間根設定檔
├── Cargo.lock             ← 依賴鎖定檔
├── book.toml              ← 文件設定
├── README.md              ← 專案說明
└── rustfmt.toml           ← 程式碼格式化設定
```

---

## 每個資料夾詳細說明

### 1. `rkyv/` — 核心程式庫（⭐ 最重要）

這是整個專案的心臟。所有零拷貝的魔法都在這裡。

```
rkyv/src/
├── lib.rs              ← 入口點，所有模組的匯出
│
├── traits.rs           ← 🔥 核心 trait：Archive、Serialize、Deserialize
│                          定義了「如何把資料變成可以零拷貝讀取的格式」
│
├── rel_ptr.rs          ← 🔥 相對指標（Relative Pointer）
│                          這是零拷貝能 work 的關鍵技術
│
├── api/                ← 使用者面對的 API
│   ├── high/mod.rs     ← 高階 API：to_bytes()、from_bytes() — 最簡單的用法
│   ├── low/mod.rs      ← 低階 API：需要自己管理 writer 和 allocator
│   └── checked.rs      ← 安全存取（有驗證資料正確性）
│
├── ser/                ← 序列化基礎設施
│   ├── mod.rs          ← Serializer 組合器
│   ├── writer/         ← Writer：負責寫入 bytes
│   │   ├── mod.rs      ← Writer trait 定義
│   │   ├── core.rs     ← Buffer（固定大小緩衝區，適用 no_std）
│   │   └── alloc.rs    ← Vec、AlignedVec、IoWriter（需要記憶體分配器）
│   ├── allocator/      ← Allocator：序列化時的暫存空間
│   │   ├── mod.rs      ← Allocator trait 定義
│   │   ├── core.rs     ← SubAllocator（堆疊式分配）
│   │   └── alloc.rs    ← Arena（自動成長的記憶體池）
│   └── sharing/        ← Sharing：處理共享指標（Rc、Arc）
│       ├── mod.rs      ← Sharing trait 定義
│       └── alloc.rs    ← Share（用 HashMap 追蹤重複指標）
│
├── de/                 ← 反序列化基礎設施
│   ├── mod.rs          ← 反序列化模組
│   └── pooling/        ← 共享指標池
│       ├── mod.rs      ← Pooling trait 定義
│       ├── core.rs     ← 型別擦除的指標處理
│       └── alloc.rs    ← Pool（用 HashMap 追蹤已反序列化的共享指標）
│
├── vec.rs              ← ArchivedVec — Vec 的零拷貝版本
├── string/             ← ArchivedString — String 的零拷貝版本
│   ├── mod.rs          ← 主要實作
│   └── repr.rs         ← 字串表示法（短字串內嵌、長字串用指標）
├── boxed.rs            ← ArchivedBox — Box 的零拷貝版本
├── option.rs           ← ArchivedOption — Option 的零拷貝版本
├── result.rs           ← ArchivedResult — Result 的零拷貝版本
├── rc.rs               ← Rc、Arc 的零拷貝版本
│
├── collections/        ← 集合型別
│   ├── swiss_table/    ← 🔥 ArchivedHashMap（用 SwissTable 演算法）
│   │   ├── table.rs    ← 核心 hash table 實作
│   │   ├── map.rs      ← ArchivedHashMap
│   │   └── set.rs      ← ArchivedHashSet
│   ├── btree/          ← ArchivedBTreeMap、ArchivedBTreeSet
│   └── index_map/      ← ArchivedIndexMap、ArchivedIndexSet
│
├── primitive.rs        ← 原始型別（i32、u64 等）的 archived 版本
├── with.rs             ← Wrapper 型別（自定義序列化行為）
├── seal.rs             ← Seal 機制（安全的可變存取）
├── niche/              ← Niche 最佳化（壓縮記憶體用量）
├── hash.rs             ← 雜湊函數支援
├── place.rs            ← Place 型別（指向未初始化記憶體的安全抽象）
│
├── impls/              ← 各種型別的 trait 實作
│   ├── core/           ← Rust 核心型別（bool、char、整數、tuple 等）
│   ├── alloc/          ← 需要 alloc 的型別（String、Vec、Box、Rc、Arc）
│   ├── std/            ← 需要 std 的型別（HashMap、BTreeMap、PathBuf 等）
│   └── ext/            ← 外部 crate 支援（hashbrown、uuid、bytes 等）
│
├── util/               ← 工具函式
│   └── alloc/
│       ├── aligned_vec.rs  ← AlignedVec（對齊的 byte 陣列）
│       └── arena.rs        ← Arena 記憶體池
│
├── validation/         ← 資料驗證（可選功能）
│   ├── archive/        ← 驗證 archived 資料的正確性
│   └── shared/         ← 驗證共享指標
│
├── tuple.rs            ← Tuple 型別的支援
├── time.rs             ← 時間型別的支援
├── net.rs              ← 網路型別的支援（IP 位址等）
├── ffi.rs              ← FFI 型別的支援（CStr 等）
└── ops.rs              ← 運算子 trait 實作
```

### 2. `rkyv_derive/` — 巨集（Procedural Macros）

```
rkyv_derive/src/
├── lib.rs              ← 入口點：定義 #[derive(Archive)]、#[derive(Serialize)] 等
├── archive.rs          ← Archive derive 的實作（產生 ArchivedXxx 結構體）
│   ├── struct.rs       ← 處理 struct
│   ├── enum.rs         ← 處理 enum
│   └── printing.rs     ← 共用的命名/可見度邏輯
├── serialize.rs        ← Serialize derive 的實作
├── deserialize.rs      ← Deserialize derive 的實作
├── portable.rs         ← Portable derive 的實作
├── attributes.rs       ← 解析 #[rkyv(...)] 屬性
├── repr.rs             ← 處理 #[repr(...)] 表示法
├── serde.rs            ← Serde 整合支援
└── util.rs             ← 工具函式
```

白話文：當你寫 `#[derive(Archive, Serialize, Deserialize)]` 時，Rust 編譯器會呼叫這個 crate 裡的程式碼，**自動幫你產生**對應的 `ArchivedXxx` 型別和 trait 實作。你不用自己手寫那些重複的程式碼。

### 3. `rkyv_dyn/` — 動態型別支援

讓你可以序列化 `dyn Trait`（trait object）。這是進階功能，一般使用者不太常用。目前在工作區中被註解掉了（`Cargo.toml` 裡被 comment out）。

### 4. `benchlib/` — 效能測試庫

提供效能測試的共用工具。裡面有三個 benchmark：
- `log.rs` — 模擬 log 資料的序列化效能
- `mesh.rs` — 3D mesh 資料
- `minecraft_savedata.rs` — Minecraft 存檔資料

### 5. `book_src/` — 官方文件

用 mdBook 格式寫的文件，包含：
- 動機（為什麼需要 rkyv）
- 零拷貝反序列化的原理
- 架構說明（相對指標、Archive、Serialize、Deserialize）
- 格式規範
- 常見問題

---

## 重要的依賴套件

| 套件 | 用途 | 白話文 |
|------|------|--------|
| `ptr_meta` | 指標元資料操作 | 讓你處理胖指標（如 `&[T]` 裡的長度資訊） |
| `rend` | 端序無關的型別 | 確保 `u32` 在大端/小端機器上都一樣 |
| `rancor` | 錯誤處理 | 靈活的錯誤型別系統 |
| `munge` | bit 操作 | 安全地操作未初始化記憶體 |
| `bytecheck` | 資料驗證 | 確保 bytes 是合法的資料 |
| `proc-macro2` / `syn` / `quote` | 巨集工具 | 幫 rkyv_derive 解析和產生 Rust 程式碼 |

---

## Feature Flags（功能開關）

rkyv 有很多可以開關的功能：

### 格式控制（這些會改變二進制格式，不同設定的資料不相容！）
- `little_endian` / `big_endian` — 位元組順序（預設小端序）
- `aligned` / `unaligned` — 是否對齊（預設對齊）
- `pointer_width_16` / `pointer_width_32` / `pointer_width_64` — 指標寬度（預設 32 位元）

### 功能控制
- `alloc` — 啟用需要記憶體分配的功能（Vec、String 等）
- `std` — 啟用需要標準庫的功能（HashMap、PathBuf 等）
- `bytecheck` — 啟用資料驗證

---

## 入門建議

如果你是第一次看這個專案，建議的閱讀順序：

1. **先看 `rkyv/examples/readme.rs`** — 知道怎麼用
2. **看 `book_src/motivation.md`** — 知道為什麼需要
3. **看 `book_src/zero-copy-deserialization.md`** — 知道核心概念
4. **看 `rkyv/src/traits.rs`** — 理解三大 trait
5. **看 `rkyv/src/rel_ptr.rs`** — 理解相對指標
6. **看 `rkyv/src/api/high/mod.rs`** — 理解高階 API

後面的篇章會一一深入這些重要的源碼。
