# rkyv 總結：把整個架構串起來 + Debug Logging 教學

## 一、一句話總結 rkyv

> rkyv 把你的 Rust 資料結構「照相」成一塊連續的 bytes，照片本身就是可以直接使用的資料結構，不需要「沖洗」（反序列化）。

---

## 二、架構全景圖

```
                        ┌─────────────────────────────────────────────────────────┐
                        │                    使用者的程式碼                         │
                        │  #[derive(Archive, Serialize, Deserialize)]              │
                        │  struct Player { name: String, score: u32 }             │
                        └──────────────────────┬──────────────────────────────────┘
                                               │
                        ┌──────────────────────┼──────────────────────────────────┐
                        │          rkyv_derive  │  編譯時 Macro                    │
                        │                      ▼                                  │
                        │  ┌──────────────────────────────────────┐               │
                        │  │ 自動產生：                             │               │
                        │  │ • ArchivedPlayer (#[repr(C)])        │               │
                        │  │ • PlayerResolver                     │               │
                        │  │ • impl Archive for Player            │               │
                        │  │ • impl Serialize<S> for Player       │               │
                        │  │ • impl Deserialize<Player> for Arch. │               │
                        │  └──────────────────────────────────────┘               │
                        └─────────────────────────────────────────────────────────┘
                                               │
                        ┌──────────────────────┼──────────────────────────────────┐
                        │              rkyv 核心 │                                 │
                        │                      ▼                                  │
                        │  ┌─────────────┐  ┌───────────┐  ┌──────────────┐      │
                        │  │  序列化路徑  │  │ 零拷貝存取 │  │  反序列化路徑 │      │
                        │  │             │  │           │  │              │      │
                        │  │ to_bytes()  │  │ access()  │  │ from_bytes() │      │
                        │  │      │      │  │     │     │  │      │      │      │
                        │  │      ▼      │  │     ▼     │  │      ▼      │      │
                        │  │ Serializer  │  │ 指標 cast │  │ Deserialize │      │
                        │  │ ┌────────┐  │  │ (O(1)!!)  │  │ trait 遞迴  │      │
                        │  │ │Writer  │  │  │           │  │ 還原每個欄位 │      │
                        │  │ │Allocat.│  │  └───────────┘  │              │      │
                        │  │ │Sharing │  │                 └──────────────┘      │
                        │  │ └────────┘  │                                       │
                        │  └─────────────┘                                       │
                        │                                                         │
                        │  底層機制：                                               │
                        │  ┌────────────┐  ┌──────────┐  ┌───────────────┐       │
                        │  │ RelPtr     │  │ Portable │  │ AlignedVec    │       │
                        │  │ 相對指標    │  │ 安全布局  │  │ 對齊記憶體     │       │
                        │  └────────────┘  └──────────┘  └───────────────┘       │
                        └─────────────────────────────────────────────────────────┘
```

---

## 三、三條路徑

### 路徑 1：序列化（Rust 物件 → bytes）

```
Player { name: "Alice", score: 100 }
         │
         │ to_bytes()
         ▼
┌─────────────────────────────────────────┐
│ 1. Serialize::serialize(&player, ser)   │
│    ├→ name.serialize(ser)               │
│    │   → 把 "Alice" 寫入 buffer         │
│    │   → 回傳 StringResolver{pos: 0}    │
│    ├→ score.serialize(ser)              │
│    │   → 回傳 ()                        │
│    └→ 回傳 PlayerResolver               │
│                                         │
│ 2. align_for::<ArchivedPlayer>()        │
│    → 填充 padding                       │
│                                         │
│ 3. resolve_aligned(&player, resolver)   │
│    → 在 buffer 尾端寫入 ArchivedPlayer   │
│    → name 的相對指標指向 "Alice"         │
│    → score 直接寫入 100                  │
└─────────────────────────────────────────┘
         │
         ▼
[A l i c e] [padding] [ArchivedPlayer: name_offset=-X, name_len=5, score=100]
 ↑ 位址 0              ↑ buffer 尾端
```

### 路徑 2：零拷貝存取（bytes → 直接讀取）

```
[A l i c e] [padding] [ArchivedPlayer]
                       ↑
                       │ access() 只做：
                       │ 1. 計算根物件的位址（buffer 尾端）
                       │ 2. 把 &[u8] cast 成 &ArchivedPlayer
                       │ 3. （如果用 checked API）驗證資料合法性
                       │
                       ▼
                &ArchivedPlayer
                       │
                       │ 直接讀取：
                       │ archived.name.as_str() → "Alice"
                       │ archived.score → 100
                       │
                       │ 不需要：
                       │ ✕ 分配記憶體
                       │ ✕ 解析格式
                       │ ✕ 複製資料
                       ▼
              O(1) 完成！不管資料多大都一樣快
```

### 路徑 3：完全反序列化（bytes → 新的 Rust 物件）

```
[A l i c e] [padding] [ArchivedPlayer]
                       │
                       │ from_bytes()
                       │ 1. access() 取得 &ArchivedPlayer
                       │ 2. Deserialize::deserialize()
                       │    ├→ name: "Alice".to_string()  ← 分配新 String
                       │    └→ score: 100.to_native()
                       ▼
              Player { name: String::from("Alice"), score: 100 }
              ↑ 全新的物件，與原始 bytes 無關
```

---

## 四、Crate 依賴關係

```
你的程式碼
    │
    ├── rkyv（核心庫）
    │   ├── rkyv_derive（編譯時產生程式碼）
    │   │   ├── proc-macro2
    │   │   ├── syn
    │   │   └── quote
    │   ├── ptr_meta（指標元資料，用於 unsized type）
    │   ├── rend（端序型別，如 u32_le、u32_be）
    │   ├── rancor（錯誤處理）
    │   ├── munge（安全操作未初始化記憶體）
    │   └── bytecheck（可選：資料驗證）
    │
    └── rkyv_dyn（可選：trait object 序列化）
        └── rkyv_dyn_derive
```

---

## 五、關鍵設計決策回顧

| 設計選擇 | 原因 | 效果 |
|----------|------|------|
| 相對指標取代絕對指標 | 讓 buffer 可以在任意位址使用 | 支援 mmap、跨程序共享 |
| #[repr(C)] 取代 #[repr(Rust)] | 固定記憶體布局 | 跨平台、跨編譯器版本相容 |
| 兩階段序列化（Serialize + Resolve） | 子物件必須先寫入 | 正確的深度優先布局 |
| 組合式 Serializer（Writer + Allocator + Sharing） | 不同場景需要不同組件 | 支援 no_std 到 full std |
| 端序明確的原始型別 | 跨大端/小端平台 | 真正的可移植格式 |
| 預設 32 位元指標寬度 | 大多數場景不需要 > 4GB | 節省空間 |
| SSO 短字串最佳化 | 大多數字串很短 | 減少指標跳轉 |

---

## 六、Debug Logging 教學

為了理解 rkyv 的資料流動，你可以在關鍵位置加入 logging。以下教你怎麼做。

### 步驟 1：建立 logging 工具

在 `rkyv/src/` 目錄下建立一個簡單的 log 模組，或者直接在你的測試程式裡使用：

```rust
// 你可以在你的測試程式或 example 中加這個函式
use std::fs::OpenOptions;
use std::io::Write;

fn log_to_file(msg: &str) {
    let mut file = OpenOptions::new()
        .create(true)
        .append(true)
        .open("rkyv_debug.log")
        .unwrap();
    writeln!(file, "{}", msg).unwrap();
}
```

### 步驟 2：追蹤序列化過程

在 `rkyv/src/ser/writer/mod.rs` 的 `WriterExt` 中加入 log：

```rust
// 在 rkyv/src/ser/writer/mod.rs 的 WriterExt::resolve_aligned 方法中

unsafe fn resolve_aligned<T: Archive + ?Sized>(
    &mut self,
    value: &T,
    resolver: T::Resolver,
) -> Result<usize, E> {
    let pos = self.align_for::<T::Archived>()?;

    // ===== 加入這段 debug logging =====
    #[cfg(feature = "std")]
    {
        use std::fs::OpenOptions;
        use std::io::Write as IoWrite;
        if let Ok(mut file) = OpenOptions::new()
            .create(true)
            .append(true)
            .open("rkyv_debug.log")
        {
            let _ = writeln!(
                file,
                "[resolve_aligned] type={}, pos={}, size={}, align={}",
                core::any::type_name::<T>(),
                pos,
                core::mem::size_of::<T::Archived>(),
                core::mem::align_of::<T::Archived>(),
            );
        }
    }
    // ===== debug logging 結束 =====

    // ... 原本的邏輯
    Ok(pos)
}
```

### 步驟 3：追蹤 Writer 的寫入

在 `rkyv/src/ser/writer/alloc.rs` 的 `AlignedVec` Writer 實作中：

```rust
// 在 impl Writer<E> for AlignedVec 中

fn write(&mut self, bytes: &[u8]) -> Result<(), E> {
    // ===== 加入這段 debug logging =====
    #[cfg(feature = "std")]
    {
        use std::fs::OpenOptions;
        use std::io::Write as IoWrite;
        if let Ok(mut file) = OpenOptions::new()
            .create(true)
            .append(true)
            .open("rkyv_debug.log")
        {
            let _ = writeln!(
                file,
                "[Writer::write] pos={}, writing {} bytes: {:02x?}",
                self.len(),
                bytes.len(),
                &bytes[..bytes.len().min(32)],  // 最多顯示 32 bytes
            );
        }
    }
    // ===== debug logging 結束 =====

    self.extend_from_slice(bytes);
    Ok(())
}
```

### 步驟 4：追蹤相對指標的建立

在 `rkyv/src/rel_ptr.rs` 的 `RawRelPtr::try_emplace` 中：

```rust
pub fn try_emplace<E: Source>(to: usize, out: Place<Self>) -> Result<(), E> {
    let from = out.pos();
    let offset = signed_offset::<E>(from, to)?;

    // ===== 加入這段 debug logging =====
    #[cfg(feature = "std")]
    {
        use std::fs::OpenOptions;
        use std::io::Write;
        if let Ok(mut file) = OpenOptions::new()
            .create(true)
            .append(true)
            .open("rkyv_debug.log")
        {
            let _ = writeln!(
                file,
                "[RelPtr::emplace] from={}, to={}, offset={}",
                from, to, offset
            );
        }
    }
    // ===== debug logging 結束 =====

    // ... 原本的邏輯
    Ok(())
}
```

### 步驟 5：追蹤 Sharing（共享指標去重）

在 `rkyv/src/ser/sharing/alloc.rs` 中：

```rust
fn start_sharing(&mut self, address: usize) -> SharingState {
    let result = match self.shared_address_to_pos.entry(address) {
        Entry::Vacant(vacant) => {
            vacant.insert(None);
            SharingState::Started
        }
        Entry::Occupied(occupied) => {
            if let Some(pos) = occupied.get() {
                SharingState::Finished(*pos)
            } else {
                SharingState::Pending
            }
        }
    };

    // ===== 加入這段 debug logging =====
    #[cfg(feature = "std")]
    {
        use std::fs::OpenOptions;
        use std::io::Write;
        if let Ok(mut file) = OpenOptions::new()
            .create(true)
            .append(true)
            .open("rkyv_debug.log")
        {
            let state_str = match &result {
                SharingState::Started => "Started (first time)",
                SharingState::Finished(pos) => "Finished (already at pos)",
                SharingState::Pending => "Pending (CYCLIC!)",
            };
            let _ = writeln!(
                file,
                "[Sharing::start] address=0x{:x}, state={}",
                address, state_str
            );
        }
    }
    // ===== debug logging 結束 =====

    result
}
```

### 步驟 6：執行並查看 log

```bash
# 先清除舊的 log
rm -f rkyv_debug.log

# 執行測試或範例
cd /Users/stanhsu/projects/rkyv
cargo run --example readme 2>&1

# 查看 log
cat rkyv_debug.log
```

### 預期的 log 輸出（示意）

```
[Writer::write] pos=0, writing 5 bytes: [41 6c 69 63 65]     ← "Alice"
[Writer::write] pos=5, writing 3 bytes: [00 00 00]           ← padding
[RelPtr::emplace] from=12, to=0, offset=-12                  ← name 指向 "Alice"
[resolve_aligned] type=Player, pos=8, size=28, align=4
[Writer::write] pos=8, writing 28 bytes: [...]                ← ArchivedPlayer
```

### 不修改源碼的替代方案

如果你不想修改 rkyv 的源碼，可以在自己的型別上手動實作 Serialize 並加入 logging：

```rust
use rkyv::*;
use std::fs::OpenOptions;
use std::io::Write as IoWrite;

fn log(msg: &str) {
    let mut f = OpenOptions::new()
        .create(true).append(true)
        .open("rkyv_debug.log").unwrap();
    writeln!(f, "{}", msg).unwrap();
}

#[derive(Archive, Deserialize)]
struct Player {
    name: String,
    score: u32,
}

// 手動實作 Serialize（不用 derive）
impl<S: rancor::Fallible + ser::Writer<S::Error> + ser::Allocator<S::Error> + ?Sized>
    Serialize<S> for Player
{
    fn serialize(&self, serializer: &mut S) -> Result<PlayerResolver, S::Error> {
        log(&format!("[Player::serialize] name={:?}, score={}", self.name, self.score));
        log(&format!("[Player::serialize] serializer pos before name = {}", serializer.pos()));

        let name_resolver = self.name.serialize(serializer)?;
        log(&format!("[Player::serialize] name serialized, pos now = {}", serializer.pos()));

        let score_resolver = self.score.serialize(serializer)?;
        log(&format!("[Player::serialize] score serialized, pos now = {}", serializer.pos()));

        Ok(PlayerResolver {
            name: name_resolver,
            score: score_resolver,
        })
    }
}

fn main() {
    std::fs::remove_file("rkyv_debug.log").ok();

    let player = Player { name: "Alice".into(), score: 100 };
    log("[main] Starting serialization...");

    let bytes = rkyv::to_bytes::<rancor::Error>(&player).unwrap();
    log(&format!("[main] Serialized to {} bytes", bytes.len()));

    // 印出 buffer 內容
    log(&format!("[main] Buffer hex: {:02x?}", bytes.as_slice()));

    // 零拷貝存取
    let archived = rkyv::access::<ArchivedPlayer, rancor::Error>(&bytes).unwrap();
    log(&format!("[main] Accessed: name={}, score={}", archived.name.as_str(), archived.score));

    log("[main] Done!");
}
```

### 查看 buffer 的十六進制內容

這是最直觀的方式，看看 rkyv 實際產生了什麼 bytes：

```rust
fn dump_buffer(bytes: &[u8], filename: &str) {
    use std::fs::File;
    use std::io::Write;

    let mut f = File::create(filename).unwrap();

    writeln!(f, "Buffer size: {} bytes", bytes.len()).unwrap();
    writeln!(f, "").unwrap();

    // 每行 16 bytes
    for (i, chunk) in bytes.chunks(16).enumerate() {
        let offset = i * 16;

        // 十六進制
        let hex: Vec<String> = chunk.iter().map(|b| format!("{:02x}", b)).collect();
        let hex_str = hex.join(" ");

        // ASCII
        let ascii: String = chunk.iter().map(|&b| {
            if b.is_ascii_graphic() || b == b' ' {
                b as char
            } else {
                '.'
            }
        }).collect();

        writeln!(f, "{:04x}: {:<48} |{}|", offset, hex_str, ascii).unwrap();
    }
}

// 使用
let bytes = rkyv::to_bytes::<rancor::Error>(&player).unwrap();
dump_buffer(bytes.as_slice(), "buffer_dump.log");
```

預期輸出（`buffer_dump.log`）：

```
Buffer size: 32 bytes

0000: 41 6c 69 63 65 00 00 00 00 00 00 00 00 00 00 00  |Alice...........|
0010: 00 00 00 00 00 00 00 05 64 00 00 00              |........d...|
```

---

## 七、常見使用場景

| 場景 | 建議做法 |
|------|---------|
| 遊戲存檔 | `to_bytes` → 寫入檔案 → `mmap` + `access` 讀取 |
| 微服務 RPC | `to_bytes` → 網路傳送 → `access` 零拷貝讀取 |
| 資料庫快取 | `to_bytes` → 存入 Redis → `access` 讀取 |
| 嵌入式系統 | `Buffer` + `SubAllocator` → 固定大小序列化 |
| 大量資料處理 | `AlignedVec` + `Arena`（重用記憶體）→ 批次序列化 |

---

## 八、學習路線建議

```
階段 1：基本使用（30 分鐘）
├── 讀 examples/readme.rs
├── 試著序列化/反序列化自己的 struct
└── 理解 to_bytes、access、from_bytes

階段 2：理解原理（2 小時）
├── 讀本學習系列的 01-04
├── 理解相對指標
├── 理解 Archive/Serialize/Deserialize trait
└── 加入 debug logging 觀察資料流

階段 3：進階使用（1-2 天）
├── 使用 #[rkyv(with = ...)] 自訂序列化
├── 處理版本相容性（backwards_compat example）
├── 使用 bytecheck 做資料驗證
└── 使用低階 API（no_std 環境）

階段 4：深入源碼（持續）
├── 讀 SwissTable（ArchivedHashMap）的實作
├── 讀 derive macro 的程式碼產生邏輯
├── 理解 Seal 機制（安全的可變存取）
└── 理解 niche 最佳化
```

---

## 九、快速參考

### 序列化

```rust
use rkyv::{Archive, Serialize, Deserialize, to_bytes};

#[derive(Archive, Serialize, Deserialize)]
struct MyData { /* ... */ }

let data = MyData { /* ... */ };
let bytes = to_bytes::<rancor::Error>(&data).unwrap();
```

### 零拷貝讀取

```rust
use rkyv::access;

let archived = access::<ArchivedMyData, rancor::Error>(&bytes).unwrap();
// 直接使用 archived
```

### 完全反序列化

```rust
use rkyv::from_bytes;

let data: MyData = from_bytes::<MyData, rancor::Error>(&bytes).unwrap();
```

### 不安全但更快的讀取（跳過驗證）

```rust
let archived = unsafe { rkyv::access_unchecked::<ArchivedMyData>(&bytes) };
```

---

## 十、最後的最後

rkyv 是一個工程上的傑作。它的核心洞察很簡單：

> **如果序列化的格式就是記憶體中的格式，那反序列化就不需要做任何事。**

但要實現這個想法，需要解決大量的工程問題：
- 怎麼讓指標可移植？→ 相對指標
- 怎麼讓布局穩定？→ #[repr(C)] + Portable trait
- 怎麼讓端序一致？→ rend crate
- 怎麼處理動態大小的資料？→ 兩階段序列化（Serialize + Resolve）
- 怎麼處理共享指標？→ Sharing + Pooling
- 怎麼讓使用者不用手寫這些？→ Derive macros

理解了這些，你就掌握了 rkyv 的全貌。祝學習愉快！
