<p align="center"><img src="assets/logo.svg" alt="WinRust" width="160"></p>

<h1 align="center">WinRust</h1>

**用 Rust 編寫的 Windows 外殼：比系統內建的更快、更輕。** 一批原生小程式（不用 .NET，不用 Electron）取代掉 Windows 的部件：工作列、檔案總管、檔案搜尋、工作管理員，另外還有磁碟清理、磁碟佔用圖和圖片檢視器。一個安裝程式全部裝好，一個按鈕全部解除安裝。

[English](README.md) | [Русский](README.ru.md) | [日本語](README.ja.md) | [Português (Brasil)](README.pt-BR.md) | [简体中文](README.zh.md) | **繁體中文**

<p align="center">
  <a href="https://github.com/Lemxy/WinRust/releases/latest"><img src="https://img.shields.io/github/v/release/Lemxy/WinRust?style=for-the-badge&logo=github&label=release&color=B7410E" alt="Latest release"></a>
  <a href="https://github.com/Lemxy/WinRust/releases"><img src="https://img.shields.io/github/downloads/Lemxy/WinRust/total?style=for-the-badge&label=downloads&color=0078D4" alt="Downloads"></a>
  <a href="https://github.com/Lemxy/WinRust/actions/workflows/build.yml"><img src="https://img.shields.io/github/actions/workflow/status/Lemxy/WinRust/build.yml?branch=main&style=for-the-badge&logo=githubactions&logoColor=white&label=build" alt="Build"></a>
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-join-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord"></a>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/Windows-10%20%7C%2011%20x64-0078D4?style=flat-square" alt="Windows 10 | 11 x64">
  <img src="https://img.shields.io/badge/made%20with-Rust-B7410E?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/no-.NET%20%C2%B7%20Electron-6E5494?style=flat-square" alt="No .NET, no Electron">
  <img src="https://img.shields.io/badge/license-MIT%20%7C%20Apache--2.0-555?style=flat-square" alt="License">
  <a href="https://github.com/Lemxy/WinRust/stargazers"><img src="https://img.shields.io/github/stars/Lemxy/WinRust?style=flat-square&logo=github&color=E3B341" alt="Stars"></a>
</p>

<p align="center">
  <a href="https://github.com/Lemxy/WinRust/releases/latest"><b>⬇ 下載 WinRust.exe</b></a> ·
  <a href="#安裝">安裝</a> ·
  <a href="#裝了些什麼">包含什麼</a> ·
  <a href="#社群">社群</a> ·
  <a href="https://discord.gg/5H4r7kBsxP">Discord</a>
</p>

<p align="center"><img src="assets/th.jpg" alt="WinRust" width="480"></p>

> [!WARNING]
> **請先讀這裡。** WinRust 會關閉 Windows 搜尋、隱藏工作列，還可以把檔案總管當作外殼關掉。exe 沒有程式碼簽名，SmartScreen 會報警。安裝前會建立還原點，但仍建議先在一臺備用機器或虛擬機器裡試。

## 安裝

1. 從[最新版本](https://github.com/Lemxy/WinRust/releases/latest)下載 `WinRust.exe`（Windows 10/11，x64）。
2. 以管理員身份執行它。
3. 勾選需要的元件，然後按安裝按鈕。全新安裝時 `rust-explorer` 預設不勾選，勾上它才會取代 Windows 檔案總管外殼（也可以在 topbar 那一行的齒輪裡開啟 **Shell: rust-explorer** 開關）。元件會按正確順序安裝；某個失敗或被跳過不會中斷其它元件，視窗裡會列出哪裡出了問題。

**先試用：** 尚未安裝任何元件時，第一頁有 **免安裝試用 15 分鐘**：工作列、開始選單和快速設定從臨時資料夾執行，結束後關閉，Windows 工作列恢復。不會安裝任何東西。

Windows 搜尋是可選項：在精簡過的 Windows 上（例如去掉 Windows 搜尋服務的去臃腫 LTSC 映像），這一步會被跳過並給出警告，而不是讓安裝失敗。

如果 UAC 要求的是**另一個管理員**的密碼，那麼按使用者儲存的設定（啟動項、計劃任務、PowerShell 設定檔、搜尋權限）仍然寫到當前登入的使用者名稱下，而不是你輸入的那個管理員。安裝程式判斷不出當前使用者時，會在改動任何東西之前停下。

**自動更新：** 首次安裝後，計劃任務 `WinRust-update`（以 SYSTEM 執行，不彈 UAC）會在開機時和每天一次檢查最新版本。它下載新的 `WinRust.exe`（以及版本單獨附帶的程式），用項目金鑰簽名的清單逐個校驗檔案（被篡改或未簽名的版本會被拒絕）；然後新的 `WinRust.exe` 會取代與其內建版本不同的已安裝程式。只取代已經安裝過的檔案。正在執行的程式會在下次啟動（登入或重新啟動）時換到新版本。日誌：`%ProgramData%\plugin-launcher\install.log`（`autoupdate:` 開頭的行）。想關掉它，就在「工作排程器」裡停用 `WinRust-update` 任務；**全部移除**會刪除這個任務。

**手動更新：** 從 releases 頁面下載新的 `WinRust.exe`，以管理員身份執行，選要更新或安裝的元件。更新時已安裝的 `rust-explorer` 預設保持勾選。你的設定和儲存下來的 Windows 原值都會保留。

安裝程式開啟時是英文。右上角是語言下拉式選單（English、Русский、日本語、Português (Brasil)、簡體中文、繁體中文、Čeština（沒有捷克語譯文的文字顯示英文）），工作列的齒輪裡也有同一份清單（**工作列設定 → 語言**），rust-settings 的「個人化」頁裡同樣可以切換（**介面語言**）。選擇儲存在 `%ProgramData%\WinRust\lang.txt`（`en`、`ru`、`ja`、`pt`、`zh`、`zh-tw`、`cs`）：所有正在執行的 WinRust 程式都會在一秒內切換，不需重新啟動（視窗開啟時產生的部分文字，例如選單或列標題，會在下次開啟時換成新語言）。

## 解除安裝

- 安裝程式視窗裡的**全部移除**會復原一切：Windows 搜尋、工作列、檔案總管和相關服務都會回來。
- 沒有安裝程式時（例如被防毒軟體刪除）：**設定 → 應用 → 已安裝的應用 → WinRust → 解除安裝**，效果與“移除 WinRust”相同。
- 一次卸一個外掛：`plugin-launcher uninstall <plugin>`（見[命令列](#命令列)）。
- **如果螢幕上的工作列或桌面沒了：** 按 Ctrl+Alt+Del → 工作管理員 → 執行新任務 → `explorer.exe`，然後執行安裝程式並按「全部移除」。

解除安裝時 `rust-explorer` 會還原安裝前儲存的服務啟動型別和 svchost 分組閾值。沒有這些備份的舊安裝會保留當前值，並給出一條警告。

## 裝了些什麼

| 外掛 | 你會得到什麼 | 它改動了 Windows 的什麼 |
|---|---|---|
| **rust-search** | 涵蓋全部 NTFS 磁碟機的檔案搜尋，Alt+Space。配合 topbar 時 Win+R 開啟它的「執行」模式：歷程記錄、資料夾自動完成（Tab）、Ctrl+Shift+Enter 以管理員身份執行。Win+S 也能開啟搜尋。檔案結果上方有即時結果：小算盤（`2+2*2`，Enter 複製）、按名稱開啟 Windows 工具和設定、`kill <名稱>` 結束程式、你的模組裡的命令。**模組商店**固定在開始選單頂部（或輸入 `mods`）：用 WinRust 模組語言寫的社群模組（快速鍵、搜尋命令、計時器、對視窗 / 電池 / 剪貼簿的回應、工作列小工具、文字擴充；在沙箱中執行，安裝前顯示所需權限），經稽核並簽名的標有 **✓ 已稽核**（[製作自己的模組](mods/README.md)） | 關閉 Windows 搜尋服務、攔截 SearchHost.exe、隱藏工作列搜尋框 |
| **rtaskmgr-win32** | 工作管理員（Ctrl+Shift+Esc 開啟它） | `taskmgr.exe` 被重定向到它（系統檔案本身不動）。同時裝 **rs-du** 磁碟清理。**加速**頁裡有一批自願開啟、可逆的開關：遊戲 / 工作設定檔（停止背景服務、關閉啟動器或同步類應用，之後再把它們啟動回來；遊戲配置開啟期間，佔滿一個核心的背景程式會進入效率模式）、清理記憶體備用快取（立即，或 topbar 執行時自動）、攔截 Windows 開始選單、小工具和「手機連線」的處理程序、用每週一次的 `winget upgrade` 代替第三方更新器、給建置快取和遊戲庫加 Defender 排除項、更快的 NTFS（不記錄最後訪問時間、不用 8.3 短名）、廣告攔截 hosts 檔案、減少背景活動（Store 應用程式不在背景執行、不在電腦間分享更新、啟動項不再延遲），以及關閉基於虛擬化的安全性和記憶體完整性（遊戲更快，核心防護變弱；會先詢問）。**啟動項**頁還會列出登入/啟動任務和第三方自啟動服務，並給出它們各自拖慢了最近幾次啟動多少（用 Windows 自己的啟動日誌）。**什麼在變慢**頁顯示驅動程式耗時（DPC/中斷）、無回應的視窗、慢磁碟和啟動耗時。解除安裝會把這一切改回去 |
| **topbar** | Windows 11 風格的工作列：視窗、時鐘、音量、各種選單沒有檔案總管時也會彈出通知；可以隱藏搜尋、工作檢視和齒輪按鈕；還有寬搜尋框、文字大小設定和觸控鍵盤按鈕。新選項：圖示置中；每個顯示器的工作列只顯示該顯示器的視窗；多視窗點選顯示預覽；PrtSc 擷取區域；可關閉 Alt+Tab 懸停選擇和商店橫幅。點選通知可檢視全文，網路清單中有 VPN 按鈕。 | 隱藏系統工作列。同時裝 **reshell**（快速鍵：Win+Ctrl+1/2/3 和 Win+\` 切換桌面（Win+1..9 開啟欄上的應用程式按鈕）、Win+D 顯示桌面、Win+I 開啟設定、Win+E 開啟檔案總管；欄當掉它會把工作列找回來）、**rs-du**，以及 PowerShell 設定檔裡的一段（`zoxide`、`grep`=rg、`ll`=eza、`cat`=bat；沒裝就什麼都不做）。齒輪（或工作列右鍵選單裡的**工作列設定**）開啟一個設定視窗，左側是分類：主題與顏色（樣式、欄和 WinRust 視窗的任何顏色、欄的不透明度）、已儲存的外觀（儲存自己的一套外觀並在其間切換）、位置與大小（底部 / 頂部 / 左側 / 右側、自動隱藏、欄、圖示和文字的大小）、工作列按鈕（置中或像 Windows 10 那樣靠左、開始按鈕放在最左角、顯示哪些按鈕）、視窗與通知（貼齊、並排、每個顯示器都有工作列、Alt+Tab）、語言和重設；變更立即生效，也可以用鍵盤操作（方向鍵、Enter、Tab、Esc）。應用程式按鈕可拖曳調整順序 另外：開始選單按其中的資料夾對應用程式分組（固定的應用程式在上方，其餘應用程式仍然列出）；啟用寬搜尋框後可直接在框中輸入，結果在其上方開啟；內建 CPU 和記憶體小工具；每個附加顯示器的工作列可以顯示各自選定的系統匣圖示；拖曳視窗時點選中鍵可將其移到下一個顯示器。 |
| **rust-explorer** | 帶分頁的檔案總管，還有桌面左側窗格包含資源回收筒、WSL 和 OneDrive；可在終端 / VS Code 中開啟；可選所有資料夾使用同一視窗；支援與手機互相複製檔案。 | 資料夾和磁碟機在它裡面開啟；**檔案總管不再是外殼**（topbar 出問題時它會自己回來）。全新安裝時，會在能備份原值的前提下調整 InventorySvc 和 DoSvc 的啟動設定，以及 svchost 分組閾值。它自帶的複製引擎（SSD 上同時複製多個檔案、大檔案用無緩衝方式、進度顯示在狀態行）和右鍵選單的**壓縮為 ZIP**（用滿所有核心）/ **解壓到這裡**（ZIP 和 7z），都是我們自己的 ZIP 引擎；`.zip` 像資料夾一樣開啟（瀏覽、往外複製、直接開啟裡面的檔案）。其它程式裡的「在資料夾中顯示」會選中該檔案（對於常見資料夾：下載、文件、桌面、圖片、音樂、影片以及已固定的資料夾，即使沒有開啟視窗也可以）；滑鼠的「後退 / 前進」鍵可用；右鍵單擊桌面可以隱藏桌面圖示、調整圖示和文字的大小，或開啟顯示設定和個人化；桌面和資料夾的選單還能在該資料夾以管理員身份開啟命令提示符或 PowerShell；手機和相機顯示在 Portable devices 下（瀏覽、開啟檔案）。需要 topbar |
| **rust-explorer-app** | 僅 rust-explorer 檔案總管，與常規 Windows 工作列一起使用（開始選單中的「WinRust Explorer」）；不需要 topbar。位於自訂安裝的「附加功能」中 | 除檔案和捷徑外不做任何變更 |
| **wiztree** | 磁碟佔用圖（開始選單裡的「WinRust Disk」） | 除了一個檔案和一個捷徑，什麼都不改 |
| **photoview** | 一個很快的圖片檢視器 | 把它加到「開啟方式」裡（不會成為預設程式） |
| **rust-settings** | 用 Rust 寫的設定：顯示（解析度、更新率）、聲音（音量）、電源計劃和磁碟機空間、按應用調音量和選裝置、夜間模式、拖曳排列顯示器、網路介面卡、每個介面卡上的 Wi-Fi（密碼或 802.1X）、VPN 和代理、移動熱點（名稱、密碼）、藍芽、應用、Windows 更新、磁碟清理、主題、關於**右鍵選單** 頁面可以關閉各程式新增到右鍵選單的項目（可恢復，檔案總管重新啟動後生效）。藍芽檔案傳輸、每個網路卡的收發流量、程式的大小和安裝日期。 | 除了一個檔案和一個捷徑，什麼都不改。Win+I 和欄上的選單會開啟這個視窗而不是 Windows 設定（只有少數罕見頁面仍然開啟系統內建的） |
| **debloat** | 關閉：遙測、診斷、Copilot、Recall、開始選單廣告、背景 Edge | 服務和登錄策略；舊值會被儲存，解除安裝時還原。**僅命令列：** `install debloat --yes` |
| **purge** | 像 Tiny11 那樣移除綑綁的垃圾：Clipchamp、新聞、天氣、Xbox 覆蓋層、Teams、Cortana、小工具、Skype 等等，外加遙測任務 | **不可逆，無法復原。** 應用會對所有使用者和映像一併移除；Microsoft Store、設定、開始選單和執行庫保留。先執行 `purge.exe`：它只列出清單。**僅命令列：** `install purge --yes`（OneDrive 和 Edge：`purge.exe --apply --onedrive --edge`） |

每一處改動都是可逆的：解除安裝會把原來的值放回去。

## 樣式

欄左端的齒輪開啟**工作列設定**；在它的**主題**頁選一個樣式，會立刻應用到欄、檔案總管（rust-explorer）和搜尋視窗（Alt+Space）：

| 樣式 | 外觀 |
|---|---|
| **正常** | Windows 11 藍，欄在底部 |
| **終端** | 黑底綠字，Consolas，直角 |
| **懸浮停靠** | 置中的膠囊形浮動欄；最大化的視窗占滿整屏，浮動欄滑到它們上面再回到下邊緣 |
| **並排** | 頂部一條細欄，琥珀色點綴，圓角同「正常」；「並排視窗」把開啟的視窗並排放好 |
| **白色道路** | 淺象牙色配金色：欄、面板和 rust-settings 背後是淡淡的多邊形三角形，有些用金色勾邊 |
| **紅寶石** | 深石榴紅配明亮的紅寶石色點綴：平滑的上下漸變，帶一層柔和光澤，出現在欄和麵板背後 |

設定視窗還能設定欄的位置（底部、左側或右側：側欄只顯示圖示，面板在旁邊彈出）和自動隱藏。

選擇儲存在 `%ProgramData%\WinRust\style.txt`。

## 基準測試

在一臺機器上的一次性測量（Windows 11 IoT Enterprise 10.0.26300、RTX 4060 Laptop、NTFS）。把它們看作數量級，而不是實驗室資料。

| 項目 | Windows | WinRust | 差別 |
|---|---|---|---|
| 檔案搜尋（rust-search 搜遍整個 C: vs `dir /s` 搜一個資料夾） | 8,340 ms | 45 ms | **185×** · 快 99.5% |
| 同上 vs `Get-ChildItem -Recurse` | 16,200 – 28,600 ms | 45 ms | **360–636×** · 快 99.7–99.8% |
| 開啟一個資料夾視窗（rust-explorer，5 次的中位數） | 420 ms | 60 ms | **7×** · 快 86% |
| 外殼記憶體（topbar + rust-explorer + rs-shell + reshell vs explorer.exe） | 366 MB | 46 MB | **8×** · 少 87% |
| 同上，再加上搜尋索引（53 MB） | 366 MB | 99 MB | **3.7×** · 少 73% |
| 檔案總管二進位制大小（現在內含 ZIP 和 7z） | 3,280 KB | 1,179 KB | **2.8×** · 小 64% |
| 工作管理員二進位制大小 | 5,791 KB | 954 KB | **6×** · 小 84% |
| 欄的閒置 CPU（最佳化後的 topbar，單核百分比） | 0.00–0.10%（explorer） | 0.05–0.10% | 與檔案總管相當 |
| 複製 5,000 個小檔案，約 160 MB（rust-explorer：IFileOperation，即檔案總管的引擎，vs 它自帶的複製引擎） | 16.3 s | 2.3 s | **7×** · 快 86% |
| 複製一個 1 GB 的檔案（同上） | 0.58 s | 0.60 s | 持平 |
| 把同樣的 5,000 個檔案打成 ZIP（`Compress-Archive` vs rust-explorer 的壓縮為 ZIP） | 48.4 s | 0.75 s | **64×** · 快 98% |

一句話：**在大小/速度測試裡快或小 64–99%，在閒置 CPU 和複製單個大檔案上與檔案總管持平。** 需要注意：rs 搜尋的是一份現成的 MFT 索引（為此佔用 53 MB 記憶體），而 `dir` 和 PowerShell 要從頭遍歷磁碟；測試時 explorer.exe 還開著視窗在執行，所以記憶體上的優勢被略微誇大了；沒有與 Windows 搜尋和系統內建的工作管理員對比。複製和 ZIP 測試（`cargo test -p rust-explorer --release bench -- --ignored`）是對剛寫入的資料各跑一次，兩邊都從記憶體快取裡讀；我們的 ZIP 略大（0.9 MB vs 0.7 MB），因為每個檔案都在自己的核心上單獨壓縮。

## 螢幕截圖

**工作列**

![桌面上的工作列](docs/screenshots/taskbar.webp)
![工作列選單](docs/screenshots/taskbar-menu.png)
![欄選單，新外觀](docs/screenshots/topbar-menu-new.png)

**工作管理員**（俄文介面）

![工作管理員](docs/screenshots/task-manager.webp)

**檔案總管**

![檔案總管](docs/screenshots/explorer.png)

---

## 社群

<p align="center">
  <a href="https://discord.gg/5H4r7kBsxP"><img src="https://img.shields.io/badge/Discord-WinRust%20community-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" height="42"></a>
</p>
<p align="center">提問、求助、想法和你的桌面配置：在 Discord 上用英語或俄語和其他使用者及開發者交流。</p>

## 給開發者

### 目錄結構
```
src/            安裝程式（plugin-launcher.exe）
  main.rs         外掛表 PLUGINS：名字、文案、安裝/解除安裝函式對、圖示
  install/        每個外掛改了什麼、怎麼復原（一個外掛一個檔案）
  cli.rs, ui.rs   命令列和視窗；兩者呼叫同一批安裝函式
common/         winrust-common：語言切換（t!/tf!: 英文、俄文、日文、巴西葡萄牙文、簡體中文、繁體中文）、UI 樣式和配色、reg.exe 輸出解析、NTFS MFT 讀取
plugins/        所有外掛的原始碼，每個都是獨立的 crate
ReShell/        reshell（桌面快速鍵、topbar 的安全網），隨 topbar 一起裝
payload.txt     內嵌進安裝程式的 exe，以及建置產物放哪裡
payload/        建置出來的那些 exe（不在 git 裡）
scripts/        建置、更新、釋出
```
全部是一個 cargo workspace（一份 `Cargo.lock`，所有 exe 都在 `target\release`）。`plugins/rust-search` 和 `plugins/chrome-rs` 單獨建置，因為它們需要 `panic = "unwind"`（見 `Cargo.toml`）。

### 新增一種語言
`t!("русский", "english", ja: "日本語", pt: "português", zh: "中文", tw: "繁體中文")` 和 `tf!(…)` 會返回當前語言的文字（不寫 `ja:`/`pt:`/`zh:` 時，這幾種語言顯示英文；不寫 `tw:` 時繁體中文顯示簡體中文）。語言清單就是 `common/src/lib.rs` 裡的 `Lang`。

### 建置
需要 Windows x64、Rust stable（1.85+）和 MSVC 工具鏈。
```powershell
powershell -ExecutionPolicy Bypass -File scripts\build-all.ps1
```
產物：`target\release\plugin-launcher.exe`，所有外掛都在裡面。先關掉正在執行的安裝程式。測試：`cargo test --workspace`（以及在 `plugins\rust-search` 裡跑 `cargo test`）。CI 在每次推送時跑同樣的步驟（`.github/workflows/build.yml`）。

| 指令碼 | 做什麼 |
|---|---|
| `build-all.ps1` | 全量：外掛 → `payload\` → 安裝程式 |
| `build-plugins.ps1` | 只建置外掛 → `payload\`（不重建安裝程式） |
| `update-plugin.ps1 <plugin>` | 不重建安裝程式，直接重編譯並重灌某個已安裝的外掛（會透過 UAC 請求管理員） |
| `user-mode.ps1`、`dev-update.ps1` | 開發者模式：從 `%LOCALAPPDATA%` 在檔案總管之上執行 topbar、rust-explorer、rs-shell 和 reshell，不用管理員就能取代它們 |
| `bench.ps1` | 搜尋和工作管理員的基準測試 |
| `publish.ps1`、`release.ps1` | 提交併推送；帶 `WinRust.exe` 的 GitHub 釋出 |

### 命令列
在**有管理員權限**的終端裡：
```
plugin-launcher list
plugin-launcher install <plugin>... --yes (一個或多個名字，或者 `all` 表示預設元件；不帶 --yes 時只列印警告)
plugin-launcher update <plugin>|all        (從 exe 旁邊的 payload\ 重灌)
plugin-launcher uninstall <plugin>
plugin-launcher rollback --yes           (全部移除)
plugin-launcher try [分鐘]               (從臨時資料夾試用工作列 15 分鐘，之後一切恢復原樣)
plugin-launcher autoupdate               (立刻檢查一次更新：WinRust-update 任務跑的就是它)
```

要在全新批次安裝裡帶上 `rust-explorer`，執行 `plugin-launcher install all rust-explorer --yes`。如果 `topbar` 已經裝好，也可以單獨安裝 `rust-explorer`。
一條命令裡的多個外掛按外掛表的順序安裝（topbar 在 rust-explorer 之前）；某個失敗不會中斷其餘的。退出碼：0 成功，1 出錯（至少一個外掛失敗），2 引數不對或缺少 `--yes`。不帶引數時開啟視窗。安裝日誌：`%ProgramData%\plugin-launcher\install.log`。

### 新增一個外掛
1. 在 `plugins/<name>` 建一個 crate，並加到根 `Cargo.toml` 的 `members` 裡。
2. 在 `payload.txt` 里加一行。
3. 寫 `src/install/<name>.rs`，裡面一對安裝/解除安裝函式（並在 `src/install/mod.rs` 里加 `mod` 行）。改動任何東西之前先儲存原值，這樣解除安裝才能還原。
4. 在 `PLUGINS`（`src/main.rs`）里加一條。視窗、它的高度和命令列會自己帶上它。

## 授權

可任選其一：[MIT](LICENSE-MIT) 或 [Apache-2.0](LICENSE-APACHE)。

---

<p align="center">
  <img src="assets/logo.svg" alt="" width="42"><br>
  <sub>用 Rust 打造 · <a href="https://discord.gg/5H4r7kBsxP">Discord</a> · <a href="https://github.com/Lemxy/WinRust/issues/new">報告問題</a> · 如果 WinRust 對你有用，請點個 Star</sub>
</p>
