# Awesome AirPods [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[English](README.md) | 繁體中文

> 精選與 Apple AirPods／AirPods Pro／AirPods Max 相關的開源專案、工具、研究與資源：協定逆向、跨平台 Companion、運動感測創意應用等。

**狀態：** 第一份公開的同類精選清單（2026-10 起）。歡迎貢獻。

**說明：** 目前**沒有**可公開刷入 AirPods 的社群自製韌體。現況是協定逆向、Companion App、韌體映像**分析**，以及創意使用 Apple 運動 API。

---

## 目錄

- [從這裡開始](#從這裡開始)
- [協定與逆向](#協定與逆向)
- [Companion 應用](#companion-應用)
  - [Android](#android)
  - [桌面（Windows／Linux／macOS）](#桌面windowslinuxmacos)
- [運動、頭追與創意玩法](#運動頭追與創意玩法)
- [韌體分析](#韌體分析)
- [學術與安全研究](#學術與安全研究)
- [閉源／商業（對照用）](#閉源商業對照用)
- [平台限制說明](#平台限制說明)
- [社群](#社群)
- [相關列表](#相關列表)
- [貢獻](#貢獻)

---

## 從這裡開始

別人會轉發的是這幾個。下面是圍繞它們的地圖，不是產品目錄。

- **[LibrePods](https://github.com/librepods-org/librepods)** — AAP 實作。Android／Linux 上的降噪、入耳偵測、電量、手勢。
- **[linux-client-for-airpods-pro](https://github.com/ozankenangungor/linux-client-for-airpods-pro)** — 在 Linux 讀 AirPods Pro 3 心率。
- **[whoisbadai](https://github.com/pavloshargan/whoisbadai)** — 把 AirPod 當手持 IMU 控制器。
- **[HeadphoneMotion](https://github.com/kulich-ua/HeadphoneMotion)** — Apple 耳機運動 API 示範。
- **[airtracker](https://github.com/crippler95/airtracker)** — 低延遲頭追，輸出 OpenTrack UDP。
- **[aap-head-tracker](https://github.com/FIocker/aap-head-tracker)** — 在 Windows 解碼 AAP 運動資料做頭追。

---

## 協定與逆向

實作或文件化 Apple Accessory Protocol（AAP）、Magic Pairing 及相關藍牙協定的專案。

- **[LibrePods](https://github.com/librepods-org/librepods)** — 完整實作 AAP，在 Android／Linux 解鎖降噪、入耳偵測、電量、手勢、對話感知等。 ([AAP Definitions](https://github.com/librepods-org/librepods/blob/main/docs/AAP%20Definitions.md))
- **[AAP-Protocol-Defintion](https://github.com/tyalie/AAP-Protocol-Defintion)** — AAP／Magic Pairing 封包與 L2CAP PSM `0x1001` 研究筆記。
- **[apple-wireshark](https://github.com/pabloaul/apple-wireshark)** — 多種 Apple 專有藍牙協定的 Wireshark dissector。
- **[librepods-rs](https://github.com/brianpht/librepods-rs)** — 精簡的 Pure Rust AAP 實作（Linux）。
- **[airpods-helper](https://github.com/superninjv/airpods-helper)** — Linux Rust daemon：AAP over L2CAP、D-Bus、CLI、GTK4 widget。
- **[airpods-tui](https://github.com/annoyedmilk/airpods-tui)** — Linux Rust TUI＋daemon（AACP）：電量、降噪模式、對話感知、柄控設定、入耳偵測、Waybar JSON（GPL-3.0）。
- **[MagicPodsCore](https://github.com/steam3d/MagicPodsCore)** — 開源 Linux 後端（WebSocket API），支援 AirPods／Beats／Galaxy Buds／Pixel Buds：電量、降噪，以及 AirPods 專屬設定（GPL-3.0）。
- **[linux-client-for-airpods-pro](https://github.com/ozankenangungor/linux-client-for-airpods-pro)** — 逆向 AirPods Pro 3 心率資料流（Linux）：BlueZ daemon，附 Rust／Python／C API 與桌面 App。
- **[openulla](https://github.com/mstampfli/openulla)** — 逆向 AirPods Pro 2（USB-C）H2 晶片的 5 GHz 無損／低延遲連結（韌體內稱 ULLA）：記錄 AAP service 4 工作階段建立、耳機狀態機與 HCI／LMP 步驟，附可經 PSM `0x1001` 啟動工作階段的 Linux 探測工具；無線電音訊層尚未破解（MIT）。
- **[MousePods](https://github.com/starman-tech/mousepods)** — 首個公開讓 AirPods 3 在 Linux 上取得頭追資料的專案：記錄 AirPods 3 不走 SensorDataWX、改用 Apple RemoteHID（經 AACP 的 HID，RTBuddy 通道 `0x800`）的協定格式，指出 L2CAP MTU 要設為 2582 運動感測器才會出現（最高約 210 Hz），並附免 root 的 BlueZ／uinput 頭控滑鼠，也支援 AirPods Pro 2（程式碼 Apache-2.0，研究發現 CC BY 4.0）。
- **[n7airpods](https://github.com/danfragoso/n7airpods)** — 在 2012 年的第七代 iPod nano 上控制 AirPods：一個 [NanoApps](https://github.com/nfzerox/NanoApps) App 加上常駐模組，直接用 nano 自己的藍牙講 AAP，以 iOS 風格頁面顯示左右耳與充電盒電量、噪音控制（含自適應）與對話感知；不需要 iPhone；實驗性質，只在一台 nano 與一副 AirPods 上測試（MIT）。

---

## Companion 應用

在非 Apple 生態提供電量、降噪、入耳偵測、開蓋彈窗等體驗。

### Android

- **[LibrePods](https://github.com/librepods-org/librepods)** — 見協定章節；目前最完整的開源 Companion。
- **[CAPod](https://github.com/d4rken-org/capod)** — 電量、入耳偵測、開蓋彈窗；支援多代 AirPods／Beats。
- **[OpenPods](https://github.com/adolfintel/OpenPods)** — 早期 Android 開源電量／狀態監控。
- **[GreenPods](https://github.com/andrewkomkov/GreenPods)** — 免 root 的 Android 夥伴 App（Kotlin／Compose）：以 BLE 取得電量、入耳偵測與自動暫停，並在較新 Android 上經 L2CAP 走 AAP 控制降噪、對話感知、耳柄設定與頭部追蹤，附各功能在系統限制下是否可用的對照表（MIT）。
- **[OpenPodsMax](https://github.com/sidnvy/OpenPodsMax)** — AirPods Max 2 的 Android 夥伴 App（免 root、免 Shizuku）：聆聽模式、個人化音量、對話感知、電量、拿下自動暫停／戴上續播，另可經 ADB 註冊，把控制項實驗性整合進 Android「已連結的裝置」設定頁；早期版本（GPL-3.0）。
- **[HyperPods-X](https://github.com/YeFeng233/HyperPods-X)** — 小米 HyperOS 的 Android App + LSPosed 模組（Kotlin／Miuix）：HyperOS 原生開蓋彈窗與超級島電量、聆聽模式與耳機回報的進階設定（EQ、按壓時長、單耳降噪等），寫入後以回讀確認、對話感知自動降低媒體音量，並把 AirPods 真實頭部姿態接入系統頭部追蹤做空間音訊；預覽版，於 HyperOS 4 搭配 AirPods 5 實機測試（GPL-3.0）。
- **[OPods](https://github.com/arkylin/OPods)** — OPPO／一加 ColorOS 的 LSPosed 模組，只在 ColorOS 官方程序內運作，沿用原廠 AirPods 彈窗與設定頁而不另做 App：噪音模式與自適應強度、對話感知、按壓與 EQ 設定、透過 ATT 的通透自訂與助聽調整、頭部姿態接收與實驗性點頭／搖頭辨識，每個控制項下方都標出使用的 AACP／ATT 封包；已在一加 13（ColorOS 17）搭配 AirPods 5 驗證，Pro 3 功能尚未實測（GPL-3.0）。
- **[CodecInjector](https://github.com/wxxsfxyzm/CodecInjector)** — 小米 HyperOS 4（Android 17、arm64）的 LSPosed 模組：把 Apple AAC-ELD（以及 Galaxy Buds 的 Samsung SSC）以軟體編碼器注入系統藍牙堆疊，經手機的 Dolby Spatializer 渲染空間音訊，並透過 HyperOS 既有的 AACP 通道訂閱 AirPods 動態資料驅動頭部追蹤；以 AirPods Pro 3 實測（GPL-3.0）。
- **[PodTide](https://github.com/Stormlyd/PodTide)** — 以 CAPod 為基礎、參考 LibrePods 協定的 Android Companion（GPL-3.0）：電量與開蓋彈窗、聆聽模式、自動連線，以及 AirPods Pro 3 心率讀取與本機歷史曲線；FOSS 版免 root，初期於 ColorOS 實測。
- **[Podlink](https://github.com/nikosszzz/podlink)** — 直接透過藍牙 L2CAP／AACP 控制 AirPods 的 Android Companion，採 Material 3 Expressive 介面：即時左右耳與充電盒電量、Pixel 風格通知與 Android 17 即時動態晶片、在 App／快速設定方塊／小工具切換降噪（含自適應強度）、自訂按壓動作、摘下自動暫停（GPL-3.0）。
- **[Apods](https://github.com/miztaadam/apods)** — 獨立撰寫（clean-room）、免 root 的 AirPods Pro 3 Android Companion，直接使用 iPhone 的藍牙協定：噪音控制模式、入耳偵測、左右耳與充電盒電量、耳柄控制、3 段 EQ 與耳機調節，並針對 ColorOS 與 One UI 積極清除背景程序做了強化；需 Android 15 以上，提供 APK 發行版（MIT）。
- **[AirPords](https://github.com/yinvoke/airpords)** — 免 root 的 Android Companion，以自行實作的 AAP 用戶端走 L2CAP（`0x1001`），提供中英文介面：通知列顯示電量與降噪模式、桌面小工具、連線彈窗、等化器（opcode `0x63` 由該專案自行解析）、通話手勢設定、播放聲音尋找耳機、韌體組建編號解碼；完整控制需 Android 17，目前僅以小米 14（HyperOS 4）搭配 AirPods 5 實測（GPL-3.0，附署名條款）。
- **[Podstem](https://github.com/Harshit-sehgal/Podstem)** — LibrePods（`android/rewrite`）的測試版分支（Kotlin／Compose），新增即時聆聽、用於即時聆聽與錄音機的語音隔離、附睡眠定時器的背景音、最長一個月的 AirPods Pro 3 心率圖表，以及耳機遺落提醒；需 Android 13 以上，README 附各手機與 Android 版本可用功能對照表；不要求網路權限，目前僅以 Galaxy S23（Android 17）搭配 AirPods Pro 3 實測（GPL-3.0）。

### 桌面（Windows／Linux／macOS）

- **[AirPodsDesktop](https://github.com/SpriteOvO/AirPodsDesktop)** — Windows／Linux（WIP）桌面體驗增強：電量、媒體等。
- **[PodBridge](https://github.com/bhemsen/PodBridge)** — Windows 免驅動開源 Companion：電量、自動播放暫停、可選 ANC。
- **[NTPods](https://github.com/arctumn/ntpods)** — 由 LibrePods Windows 移植獨立出來：電量、降噪、入耳偵測、對話感知、高音質麥克風、Pro 3 心率；驅動也開源（GPL-3.0）。
- **[winpods](https://github.com/sinanovicanes/winpods)** — 輕量 Windows Companion（Rust）：電量、連線狀態、系統匣、低電量提醒、可移動 Widget（MIT）。
- **[Earlo](https://github.com/kylianxdev/Earlo)**（原名 PodPilot）— Windows 10／11 系統匣 Companion（C#），支援 AirPods、Beats 與 Galaxy Buds：仿 iPhone 開蓋彈窗、左右耳個別電量、入耳偵測自動暫停、一鍵連線、柄部滑動音量提示；降噪模式與對話感知需搭配實驗性驅動（MIT）。
- **[NEXRON AirPods Battery Widget](https://github.com/nexron-studios/NEXRON-airpods-battery-windows)** — Windows 10／11 置頂電量 Widget（Tauri + Vue），解密加密過的 BLE 電量廣播，顯示左右耳與充電盒的精確電量；需先從同一 Apple ID 的 Mac 鑰匙圈讀取一次 `MagicAccIRK`／`MagicAccEncKey` 金鑰；完全離線（GPL-3.0）。
- **[WPods](https://github.com/FPNDev/wpods)** — Windows 11 Companion（C#），附開源驅動：開麥克風時仍維持立體聲播放（麥克風以「Headset (A2DP)」出現）、本機執行的降噪麥克風模式、含自適應的降噪控制、對話感知、個人化音量、助聽功能、Pro 3 心率、按壓設定、附近裝置彈窗；需開啟測試模式並關閉 Secure Boot（GPL-3.0）。
- **[linpods](https://github.com/DriftDeV/linpods)** — WPods 的 Linux 移植版：電量、入耳偵測、含自適應的降噪控制，並把 AirPods 立體聲麥克風做成 PipeWire 音源、音樂同時維持 A2DP 立體聲，附本機降噪麥克風模式；早期 0.1 版，核心功能已在 AirPods Pro 2 測試（GPL-3.0）。
- **[USB AirPods](https://github.com/ermanon/USB-AirPods)** — 硬體橋接：用 Raspberry Pi Pico 2 W 透過藍牙連 AirPods，在 Windows 上以 USB 音訊裝置出現，開麥克風時仍維持 48 kHz 立體聲播放（麥克風走獨立的 AACP／AAC-ELD 路徑），並附 Windows 系統匣 App 顯示左右耳與充電盒電量、切換 ANC；不使用電腦本身的藍牙、也不改 AirPods 韌體；實驗性質，已在 AirPods 4 ANC 測試（GPL-3.0）。
- **[AirPods Control for Windows](https://github.com/leosieltief-sudo/AirPodsControlTool)** — Windows 10/11 系統匣 App（.NET、WPF）：電量，以及降噪／通透／自適應／關閉與按住耳機柄的設定；透過 Windows 內建的 WSL2 與 AirPods 溝通而非未簽署驅動，不需測試模式、不用改 Secure Boot；初期版本，只在一台電腦搭配 AirPods Pro 3 測試（MIT）。
- **[PodPanel](https://github.com/fcs61/PodPanel)** — Windows 系統匣面板：左右耳與充電盒電量和配戴狀態、聆聽模式、降低音訊延遲（150 → 90／60 ms）方便玩遊戲、開麥克風時維持立體聲、摘下耳機自動暫停、同步音量條（GPL-3.0）。
- **[Near](https://github.com/jlbjulio/Near)** — 輕量 Windows Companion（Rust）：左右耳機／充電盒電量、開蓋彈窗、取出耳機時自動重連、入耳偵測暫停／續播、系統匣飛出面板（MIT）。
- **[Hop](https://github.com/Ryannen/hop-audio)** — Windows 11 單一執行檔，讓 AirPods 在 PC 與 iPhone／iPad 之間自動切換：碰 PC 就連到 PC，拿起或解鎖 iPhone／iPad 時 PC 就放手（通話中不切），靠被動監聽這些裝置透過藍牙廣播的螢幕開啟／使用中狀態；不需驅動、手機不用裝 App；拿下一耳時聲音也會轉到 PC（GPL-3.0）。
- **[AirPods Native for Windows](https://github.com/Gumko/airpods-native-win)** — 純 Rust 原生 Windows 11 Companion（Win32／Direct2D／WASAPI／WinRT）：停駐式工作列小工具、Acrylic 飛出面板、仿 iPhone 開蓋彈窗，透過微軟簽署的 `usbip-win2` 實現雙向 Apple H2 AAP（`0x1001`）控制（可維持 Secure Boot 開啟、無需測試模式），另附 AAC-ELD 高音質麥克風與 100 Hz 頭部追蹤（MIT）。
- **[PodPC](https://github.com/jallkay/PodPC)**（原名 AirPodsBar）— Windows 11 系統匣 App（C#），讓 AirPods 在 iPhone 與 PC 之間自動切換，並有開蓋電量彈窗與入耳偵測暫停；選用的代理程式部分移植自 AirPods Native for Windows，採用已簽署的 `usbip-win2` 驅動（無需測試模式），可再加上降噪控制、1% 電量與 iPhone 的「Moved to Mac」橫幅；以 AirPods Pro 3 搭配 Intel AX210 測試，經代理程式通話僅略為測試，安裝檔未簽署、會被部分防毒軟體標記（MIT）。
- **[SyncPods](https://github.com/AristarhUcolov/SyncPods)** — 以單一 Go 程式碼庫支援 Windows、Linux 與 Android：開蓋彈窗、單耳／充電盒電量與歷史紀錄、入耳偵測暫停／續播、降噪控制與 AirPods 設定，Linux 另有實驗性的助聽器與自訂通透模式；Windows 上的降噪控制與設定需安裝自帶驅動，取得簽章前只能在測試模式下運作（GPL-3.0）。
- **[AirpodsBattery-Monitor-For-Mac](https://github.com/mohamed-arradi/AirpodsBattery-Monitor-For-Mac)** — macOS 選單列電量／Widget。
- **[pods-control](https://github.com/raulgg/pods-control)** — macOS 命令列工具（Homebrew），透過未公開的 CoreAudio 屬性讀取／切換 AirPods 與 Beats 聆聽模式（關閉、通透、自適應、降噪）及對話感知（MIT）。 ([Alfred workflow](https://github.com/laipz8200/alfred-airpods)，以此為基礎的 Alfred workflow)
- **[btfo](https://github.com/damsleth/btfo)** — macOS 單檔 C CLI：透過私有 CoreAudio `'btfo'` 開關，把 AirPods（或任何回報支援 Stereo HFP 的耳機）固定在 48 kHz Stereo HFP，讓 App 開耳機麥克風時音樂不會掉成單聲道通話音質；`status` 會顯示 Stereo HFP 旗標、profile 與取樣率（MIT）。
- **[Spatial Audio Intel](https://github.com/LeonardoNXT/spatial-audio-intel)** — macOS 安裝／狀態／移除腳本，透過 feature flag 覆寫，在 Intel Mac 與黑蘋果上開啟原生空間音訊與動態頭部追蹤（Apple 官方只列 Apple silicon）；目前只在一台 i9-12900K 黑蘋果搭配 AirPods Pro 3、macOS Tahoe 26.7.3 驗證過，其他硬體未測；安裝或移除後需重開機（MIT）。
- **[Spatial Relay](https://github.com/shevlfs/spatial-relay)** — macOS 14.2 以上的選單列 App（Apple 晶片）：以 Core Audio process tap 擷取 Spotify 桌面版的立體聲輸出，再經支援「空間化立體聲」的 Apple 播放 API 播出，讓 AirPods 可對其使用空間音訊的「固定」／「頭部追蹤」選項；僅 ad-hoc 簽署、未經公證（MIT）。
- **[kAirPods](https://github.com/can1357/kAirPods)** — 原生 KDE Plasma 6 整合（Rust L2CAP 後端＋面板小工具）：電量、降噪、入耳偵測、自動播放／暫停（GPL-3.0）。
- **[LinuxPods](https://github.com/Explor3Universe/LinuxPods)** — KDE Plasma 6 plasmoid + C++ daemon。
- **[airpods-plasmoid](https://github.com/MintOcha/airpods-plasmoid)** — Plasma 6 plasmoid：精確電量（含開蓋附近 BLE）、聆聽模式（含自適應）、柄控／設定同步、入耳偵測、對話感知，以及經 `libmysofa` 的虛擬空間音訊（MIT）。
- **[EarPort](https://github.com/Anoryth/earport)** — GNOME Shell Quick Settings＋C daemon（L2CAP）：電量（含在其他裝置使用時）、降噪模式、對話感知、入耳偵測、實驗性與 Apple 裝置交接（GPL-3.0）。
- **[Cymba](https://github.com/mstroecker/Cymba)** — 原生 GNOME／libadwaita App（原名 LinuxPods (GNOME)）：經 BLE 讀電量（透過 AAP 取得廣播金鑰後可精確到 1%）、降噪模式、多組耳機切換、電量顯示於 GNOME 設定；仍在早期（GPL-3.0）。
- **[GnomePods](https://github.com/michaelcaxias/gnomepods)** — GNOME Shell 頂列擴充，作為 [LinuxPods](https://github.com/Explor3Universe/LinuxPods) `linuxpods-daemon` 的前端：左右耳機／充電盒電量、降噪模式、對話感知、單耳降噪；daemon 的 D-Bus 或 AirPods 資料中斷時會自動重啟（GPL-3.0）。
- **[omarchy-pods](https://github.com/thisisgm/omarchy-pods)** — Omarchy 面板：左右耳機／充電盒電量、聆聽模式、自適應強度、對話感知、單耳降噪、入耳偵測（MIT）。
- **[autopods](https://github.com/voltcrash/autopods)** — Linux 上 Noctalia 桌面 shell 的 AirPods 外掛，未使用 LibrePods 程式碼：電量、聆聽模式、耳柄控制、以其他麥克風錄音時維持立體聲、Pro 3 心率，以及與 iPhone 互相切換（要同時連著兩者需改一項 BlueZ 設定）；以 AirPods Pro 3 在 Fedora Asahi 上測試（MIT）。
- **[podctl](https://github.com/Rockykln/podctl)** — Linux 命令列工具＋daemon，從零實作 AAP（L2CAP PSM `0x1001`）：電量、聆聽模式、對話感知、入耳偵測自動暫停／續播，另附可選系統匣與開蓋彈窗（Apache-2.0）。
- **[MyPods](https://github.com/HanreichC/MyPods)** — 以 MagicPods 程式碼為基礎的 Qt 6／C++ Linux（及 Windows）Companion：Mac 風格開蓋彈窗、解密 BLE 廣播並透過 AAP 讀取 1% 精度電量（同步給 BlueZ／UPower）、降噪模式、對話感知、摘下暫停、iPhone 與電腦自動接手切換；已在 AirPods Max 實測，Pro 3 支援尚未驗證，程式碼大量由 AI 協助撰寫（GPL-3.0）。
- **[PodStudio](https://github.com/aleixbertranandreu/podstudio)** — 支援 AirPods 與 Beats 的 Linux 系統匣 App（Rust + Tauri）：左右耳機／充電盒電量、降噪模式、入耳偵測、等化器、使用麥克風時不會降為通話音質（H2 機型）、可輸出到 OpenTrack 的頭部追蹤，以及支援 Waybar JSON 的 CLI；Windows 版為 Beta，不含降噪控制。目前只在 AirPods Pro 3 上開發與測試（MIT）。
- **[airpods-transparency-linux](https://github.com/Taardisaa/airpods-transparency-linux)** — Linux 控制中心（Python、Qt），附系統匣與 JSON CLI，透過 AACP 通訊：電量、聆聽模式，以及自訂通透模式調整（增益、音調、環境降噪、對話增強、自己聲音音量），可左右耳分別調整、存成預設並自動備份原值；已在 Ubuntu 22.04 + AirPods Pro 3 實測，仍屬早期階段（GPL-3.0）。
- **[Aerotyne](https://github.com/azab0b/aerotyne)** — 由 LibrePods 改寫的 Linux AirPods App：每副耳機一張卡片，可手動或自動連線、預設使用 AAC、充電保護避免沒電的 AirPods Max 反覆斷線重連、Pro 3 心率（視窗、終端機或工作列顯示，從不記錄）、遊戲模式要求較小緩衝（AirPods Max 約 150 → 60 ms）、聆聽模式、電量與摘下自動暫停（GPL-3.0）。
- **[AirPods Linux Switch](https://github.com/IsaacLovisi/airpods-linux-switch)**（前身 Troca AirPods）— 讓 AirPods 在 iPhone 與 Linux PC 之間雙向自動切換：在任一 MPRIS 播放器按播放就由 PC 接手，iPhone 開始播放時 PC 會暫停並放手；Linux 沒有 iCloud 切換，改由 Python BlueZ／PipeWire 常駐程式與小型 iOS App 透過 Tailscale 溝通（MIT）。
- **[airpods-tui](https://github.com/annoyedmilk/airpods-tui)** — 亦列於協定章節；Linux TUI＋Waybar。
- **[airpods-helper](https://github.com/superninjv/airpods-helper)** — 亦列於協定章節；含 GTK4 UI。
- **[MagicPodsCore](https://github.com/steam3d/MagicPodsCore)** — 亦列於協定章節；Linux WebSocket 後端。
- **[earbeat](https://github.com/amxv/earbeat)** — 在 Mac 上即時讀取 AirPods Pro 3 心率：選單列顯示數值與最近 10 分鐘圖表，另有 `earbeat live` 指令列工具，可輸出文字／JSON／CSV；需 Apple silicon 與 macOS 14 以上，Linux 指令尚未以實機測試（Apache-2.0）。
- **[Track Two](https://github.com/Bitaru/Track-Two)** — macOS 選單列 App，讓兩人共用一台 Mac：把影片聲音同時送到兩副 AirPods 並各自調音量，兩副都是 AirPods 時可開啟對話模式，邊看片邊聽到對方說話（MIT）。
- **[AirPods Control for Logi Options+](https://github.com/TeoWeber/airpods-control-logi-options-plus)** — macOS 的 Logi Options+ 外掛，把 AirPods 聆聽模式、麥克風靜音與電量放進羅技 Actions Ring；已在 AirPods Pro 3 上測試（MIT）。

---

## 運動、頭追與創意玩法

把 AirPods 的 IMU／頭部追蹤資料用於運動、VR、控制器等——Kinapod 這條創意路線。

- **[whoisbadai](https://github.com/pavloshargan/whoisbadai)** — Kinapod 作者開源實驗：用左手 AirPod 當「數位鞭」IMU 控制器。
- **[HeadphoneMotion](https://github.com/kulich-ua/HeadphoneMotion)** — 示範 Apple `CMHeadphoneMotionManager` 耳機運動資料。
- **[AirPodsPro-Motion-Sampler](https://github.com/tukuyo/AirPodsPro-Motion-Sampler)** — 經典 iOS 範例：即時運動讀值、頭部驅動方塊／列表捲動、以 `CMHeadphoneMotionManager` 匯出 CSV（MIT）。
- **[airpods-native](https://github.com/kimmi0815/airpods-native)** — macOS 14+ Swift SDK 與 `pod-probe` CLI，透過未公開藍牙介面擷取原始六軸 IMU 數據（最高 400 Hz 加速度計／50 Hz 陀螺儀），支援裝置時脈對齊、掉包檢查、CSV 匯出與離線合成測試資料；實驗性質，於 AirPods Pro 3 實測（MIT）。
- **[AirPosture](https://github.com/allenv0/AirPosture)** — iOS（已開源）：用 AirPods 頭部運動做即時姿勢教練（MIT）。
- **[HeadsUp](https://github.com/Cagridgnn/HeadsUp)** — macOS 選單列駝背提醒，使用 AirPods 頭部追蹤：先校正坐正時的角度，頭部低於該角度持續 20 秒就發出通知，並統計每小時／每日駝背分鐘數；已簽署並通過 Apple 公證，介面支援英文／土耳其文（MIT）。
- **[airpods-posture](https://github.com/anilsrml/airpods-posture)** — Linux：經 AAP（BlueZ）讀取 AirPods 頭追資料，在 KDE Plasma 面板小工具顯示駝背提示（GPL-3.0）。
- **[airtracker](https://github.com/crippler95/airtracker)** — macOS：把 AirPods 當低延遲頭追，輸出 OpenTrack UDP。
- **[aap-head-tracker](https://github.com/FIocker/aap-head-tracker)** — Windows：經 MagicAAP 解碼 AAP 運動資料做頭追。
- **[PodMotion](https://github.com/BourbonJin/PodMotion)** — Windows 11 x64：把 AirPods 當成約 50 Hz（可選 100 Hz）的 3-DoF 頭部追蹤器，同時保留正常立體聲播放；透過綁定微軟簽章 WinUSB 的獨立 USB 藍牙接收器，經 L2CAP PSM `0x1001` 解碼 `SensorDataWX`（Secure Boot 保持開啟、不用測試簽章驅動），並以二進位或 JSON UDP 在本機輸出歐拉角／四元數，可接 OpenTrack、DAW 或自己的程式；已在 AirPods Pro 3 與 AirPods 4 ANC 搭配一款 MediaTek 接收器驗證，其他接收器屬實驗性（MIT）。
- **[HeadPilot](https://github.com/sfevfs/HeadPilot)** — Windows x64 免手滑鼠工具（中文說明文件）：以網路攝影機估計注視點、用 AirPods 頭部姿態移動游標，或兩者並用；AirPods 模式需先執行 [PodMotion](https://github.com/BourbonJin/PodMotion) 後端（Apache-2.0）。
- **[pods-head-tracker](https://github.com/batubozkan/pods-head-tracker)** — 用 Raspberry Pi 或任何有 BlueZ 的 Linux 開啟 AirPods 頭追資料流，經 Wi-Fi UDP 或 USB 序列埠把 pitch／yaw 送進 OpenTrack，也可兼當 USB 音效卡把遊戲聲音轉送到 AirPods（GPL-3.0）。
- **[auricle](https://github.com/freaktopus/auricle)** — Linux：零依賴的 Rust 用戶端，經 L2CAP PSM `0x1001` 開啟 AirPods 頭部運動通道並換算成 yaw／pitch 角度（約 23 Hz），可輸出 JSON-lines 串流、附即時儀表板的本機 HTTP API、`uinput` 頭控滑鼠，或用頭部操控的瀏覽器單車遊戲；目前只在 AirPods Pro 2 測過，屬實驗性質（MIT）。
- **[Headitude](https://github.com/DanielRudrich/Headitude)** — macOS：把 AirPods 姿態以 OSC 轉發出去（MIT）。
- **[Nod](https://github.com/ydisli/nod)** — macOS：用 AirPods 頭追免手控制滑鼠游標，主打無障礙／RSI 使用者。
- **[AirCursor](https://github.com/m-afham/AirCursor)** — macOS 選單列 App：用 AirPods 頭部運動免手控制游標，含智慧懸停點擊、耳柄單／雙／三擊（捲動）、點頭點擊與搖頭暫停；附首次啟動導覽（MIT）。
- **[AirPointer](https://github.com/oscarcreatess/airpointer)** — macOS（Apple Silicon，已測 AirPods Pro 3／AirPods 4 ANC）：把闔上的 AirPods 充電盒當空中滑鼠移動游標，輕點前方即點擊；使用前列出副作用說明（MIT）。
- **[HeadControl](https://github.com/knockkeykey/HeadControl)** — macOS（Apple Silicon、AirPods Pro 2）：把歪頭、轉頭、點頭、搖頭六種頭勢綁定到全域快捷鍵或切換 App，可逐項調整幅度、校準練習並測試頭勢間誤觸（MIT）。
- **[QuietGlass](https://github.com/clintonimaroo/quietglass)** — macOS：轉頭不看螢幕時自動模糊，使用 AirPods 頭部運動（或鏡頭）。
- **[O-Pose](https://github.com/fengkaobanli/O-Pose)** — Android（OPPO ColorOS 16，需 root）：經 AACP 讀 AirPods Pro 2 頭追，驅動系統空間音訊。
- **[ZANKYO](https://github.com/shilokuma-inc/zankyo-apple)** — iOS／iPadOS／macOS／visionOS：用 AirPods 頭部動作單手遊玩 BeatSaver 譜面的節奏遊戲。
- **[SkateFit Motion Lab](https://github.com/banddude/skatefit-airpods-motion)** — iOS 實驗：把 AirPod 固定在滑板上、與 iPhone 一起記錄運動資料，用來偵測滑板招式／manual／落地，附網頁調參主控台（MIT）。
- **[Silent Speech](https://github.com/Spiro-12/silent-speech)** — macOS + 瀏覽器：用 AirPods 動作感測器偵測無聲默念時的下顎動作，辨識七句訓練過的句子並讓 Mac 執行（傳訊息給聯絡人、調音量、播音樂、讀行事曆）；每位使用者自行訓練模型，附線上回放展示，目前只在一人身上測試過（MIT）。
- **[EDITH](https://github.com/prabindersinghh/edith-airpods)** — iOS 26 裝置端 AI 語音助理，以 AirPods Pro 為核心：喊喚醒詞或三按耳柄即可說話，回答直接在耳中播放，並透過 AirPods 動作感測器讀取點頭或搖頭；任何會傳送、刪除或改動手機以外內容的動作（包括把任務輸入筆電終端機交給 CLI 程式碼代理）都要先點頭確認；需側載安裝，並需支援 Apple Intelligence 的 iPhone（Apache-2.0）。
- **[FBT Pods](https://github.com/IROHAuwu/FBTPods)** — Windows：把 AirPods 綁在腿上，替 SteamVR／VRChat 做全身追蹤；透過獨立藍牙接收器讀取每顆耳機的動作感測器，算出臀部、膝蓋與腳的位置送給 SteamVR 當追蹤器（一副 AirPods＝一個追蹤器）；免安裝 exe，附配對與校正引導，介面支援英文／繁中／日文／韓文／西班牙文（Apache-2.0）。
- **[Animate the Inanimate](https://github.com/arisaanto/animate-the-inanimate)** — iOS + macOS 研究原型：把可對話的語音角色錨定在房間裡的實體物件上，利用別在腰間的 iPhone（ARKit）追蹤位置、搭配 AirPods 頭部追蹤空間音訊（`CMHeadphoneMotionManager`），讓每個角色的聲音從物件所在方向傳來；附離線測試、Blender 回放工具與網頁回放展示（MIT）。
- **[LookAway](https://github.com/caramelpony/LookAway)** — macOS 選單列 App，用 AirPods 動作感測器在你轉頭離開時遮住或調暗螢幕，走開時鎖定 Mac，也可順便暫停 Spotify／Apple Music（AGPL-3.0）。
- **[SpatialPods](https://github.com/domainus/decky-spatial-pods)** — SteamOS（Steam Deck、Bazzite）的 Decky Loader 外掛：PipeWire 7.1 雙耳環繞音效，頭追模式以 L2CAP `0x1001` 讀取的 AirPods IMU 四元數即時旋轉虛擬喇叭（可獨立運作、接 OpenTrack UDP，或搭配 MagicPodsCore 修補）（GPL-3.0）。
- **[OpenPocketCine](https://github.com/erik-sutton95/OpenPocketCine)** — DJI Osmo Pocket 相機的開源 iOS／Android 外接監看 App；iPhone 版可用 AirPods 頭部追蹤控制雲台（Head Lock：先校正共同的正前方，再以 Core Motion 讓水平／俯仰跟著頭轉，過舊的感測資料會被丟棄），仍屬實驗功能、僅限 iOS（Apache-2.0）。

---

## 韌體分析

用於檢視 Apple 微型裝置韌體映像的工具——**不是**可刷入的自製韌體。

- **[ftab-dump](https://github.com/19h/ftab-dump)** — 從 Apple 微型裝置 `rkos` ftab 韌體映像抽出檔案。

---

## 學術與安全研究

- **[MagicPairing](https://arxiv.org/abs/2005.07255)** ([ACM](https://dl.acm.org/doi/10.1145/3395351.3399343)) — SEEMOO／TU Darmstadt 逆向 Apple 周邊配對與安全機制。
- **[InternalBlue — magicpairing examples](https://github.com/seemoo-lab/internalblue/tree/master/examples/magicpairing)** — 與 Magic Pairing 相關的研究 PoC／範例。
- **[CVE-2026-43664](https://github.com/speedyfriend433/CVE-2026-43664)** — 說明與 Objective-C PoC：任何沙盒內的 iOS／macOS App 都能透過 `NSUserDefaults persistentDomainForName:`，在未取得任何權限的情況下讀取已配對 AirPods 的藍牙 MAC 位址（以及 150 多個系統偏好設定鍵值）；已列名於 [Apple iOS 27 安全性內容說明](https://support.apple.com/en-us/149034)（MIT）。

---

## 閉源／商業（對照用）

非開源，列出方便對照功能與產品方向。

- **[Kinapod](https://kinapod.com/)** — 把 AirPods IMU 當運動感測器的 iOS App（飛盤、跑步、保齡球、騎車、高爾夫、毽子等）。走 `CMHeadphoneMotionManager`；目前找不到公開 repo。
- **[MagicPods](https://magicpods.app/)** — 常見付費 Windows Companion（LibrePods／PodBridge README 常拿來對比）；開源 Linux 後端見 [MagicPodsCore](https://github.com/steam3d/MagicPodsCore)。

---

## 平台限制說明

- **無公開可刷韌體：** 有協定逆向與映像分析；截至目前，沒有社群可刷的 AirPods 自製韌體。
- **Android 藍牙限制：** 完整 AAP 功能可能依廠商需特定協定棧、Vendor ID spoof 或較高權限——請看各專案文件。
- **iOS 運動 API：** Kinapod 類 App 通常需關閉自動偵測耳朵，並讓掛載那隻當麥克風以維持運動資料流。
- **機型：** 功能依世代而異（AirPods 1–4、Pro 1–3、Max、Beats）；優先選有支援矩陣的專案。

---

## 社群

- LibrePods Discord／討論連結——見 [LibrePods](https://github.com/librepods-org/librepods) README。
- Hacker News、Reddit（`r/AirPods`、`r/linux`、Android 社群）——搜 “LibrePods”、“AAP”、“Kinapod”。

---

## 相關列表

- **[awesome-apple-ecosystem](https://github.com/Enzo-zsh/awesome-apple-ecosystem)** — 廣義 Apple 跨平台工具列表；Other 章節提到 AirPodsDesktop、LibrePods、MagicPods（非 AirPods 專題）。

---

## 貢獻

歡迎 PR。請：

1. 每個條目同時加到 `README.md`（英文）與 `README.zh-TW.md`（繁體中文），章節與順序一致。
2. 優先收錄有明確授權的開源專案；閉源放商業對照區。
3. 每個專案一個連結，簡述實際能做什麼。
4. 勿收錄惡意軟體、憑證竊取，或冒充 Apple 服務進行詐欺的內容。

### 想收還沒收

- 更多頭追／VR 橋接
- LibrePods 以外更完整的 AAP opcode 表
- 經驗證的 Beats／非 AirPods 耳塞支援矩陣

---

## 授權

列表文字採 [CC0](https://creativecommons.org/publicdomain/zero/1.0/)；各專案維持原授權。
