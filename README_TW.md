<p align="center">
	<a href="[https://battopt.buddha-path.top](https://battopt.buddha-path.top)">
  		<img src="assets/logo/battopt-macOS-Default-128x128.png" width="128">
  	</a>
</p>

<h1 align="center">BattOpt</h1>

<p align="center">
  <b>GUI 與 CLI 雙介面設計</b><br>
  支援 Intel 與 Apple Silicon MacBook<br>
  防止 macOS 27 意外覆蓋您的充電上限而將電池充至 100%。<br>
  <b>同時守護您的 MacBook 與安卓手機電池健康</b>
</p>

<p align="center">
  <a href="https://battopt.buddha-path.top">🌐 https://battopt.buddha-path.top</a> 
</p>


<p align="center">
  <a href="README.md">English</a> | 中文 | <a href="README_JP.md">日本語</a> | <a href="README_KR.md">한국어</a> | <a href="README_ES.md">Español</a> | <a href="README_FR.md">Français</a> | <a href="README_DE.md">Deutsch</a> | <a href="README_IT.md">Italiano</a> | <a href="README_UA.md">Українська</a> | <a href="README_RU.md">Русский</a>
</p>

---
## 🛑 致外流我 macOS 27 解決方案的人：

| |
| :--- |
| **請停止這種行為！**<br>**BattOpt** 所賺取的每一分錢都全數捐出，用於幫助有需要的人與動物，別無他用。 |

### 🌍 介面預覽 &nbsp;[(更多預覽)](https://battopt.buddha-path.top/manual_tw.html)
**BattOpt** 採用 GUI/CLI 雙介面設計，具備地點感知功能（**區域設定**），可針對「居家」、「工作」與「旅行」分別設定不同的充電限制。全新版本已正式整合 [Andish](https://github.com/js4jiang5/Andish) 核心，支援在 Mac 上遠端定時監控與保護您的安卓手機電池！
[![繁體中文 GUI](assets/screenshots/tw/gui-limit-home.png)](https://battopt.buddha-path.top/manual_tw.html)

---

## 🌟 核心功能

### 🛠 雙重互動體驗
* **直覺式 GUI：** 簡潔的原生介面，方便監控與設定。
* **強大 CLI：** 提供終端機完整控制權，適合進階使用者與自動化。
* **Apple 公證：** 已通過 Apple 安全性與相容性驗證。

### ⚡ 全方位充電限制器
* **充電限制：** 自定義上限與下限，避免高電壓壓力與頻繁微幅充電。
* **事件驅動邏輯：** 僅在電量變化時執行，讓 CPU 在大多數時間保持閒置。
* **睡眠與關機：** 在睡眠與關機時限制依然有效（支援 macOS 14.6 及更早版本）。
* **Bootcamp：** 限制器在使用者登入前即啟動，使其在 Bootcamp 中也能運作。

### 📱 跨平台手機監控 ([Andish Ecosystem](https://github.com/js4jiang5/Andish)) 🚀 NEW!
適合同時擁有 Mac 與安卓手機的雙棲使用者。透過強大的 Wi-Fi ADB 技術，將手機電池與 Mac 的選單列完美聯動（本功能基於專案 [Andish](https://github.com/js4jiang5/Andish) 模組開發，WiFi ADB 設定前置與後置作業請參考 Andish 專案）：
* **遠端定時記錄：** 每日自動讀取並追蹤安卓手機電池健康度、循環次數、溫度、電壓、ASOC、BSOH。
* **手機充電限制：** 遠端設定手機充電上限（20% - 100%），有效延長備用機與主力手機壽命。
* **手機過熱示警：** 當手機電池超過自訂的臨界溫度時，Mac 端會主動發出語音示警與系統通知（如防禦三星手機因過熱誘發綠線災情）。
* **智慧自動化（LADB 聯動）：** 支援配合手機端 LADB 與日常行程，回家連上 Wi-Fi 自動開啟無線偵錯。若 Andish 偵測到手機上的 LADB 忘記關閉，Mac 會自動遠端指令關閉手機端 LADB，維持手機省電。

### 💻 闔蓋模式 (Clamshell Mode)
適合將 MacBook 作為桌機替代方案的使用者：
* **Level 0：標準** - 必須開啟上蓋才能進行放電或校正。
* **Level 1：平衡** - 允許闔蓋放電/校正（放電時外接螢幕會進入睡眠）。
* **Level 2：極致** - 在放電/校正期間外接螢幕保持開啟狀態。

### 📍 區域感知 (Zone Awareness)
根據你的所在位置（居家/工作/旅行）自動切換充電限制。
* **居家/工作：** 🏠 每個區域可設定多達 4 組 Wi-Fi SSID，偵測到連線時自動切換限制。
* **旅行：** ✈️ 專屬的「寬鬆」限制（例如：90%），確保出門在外有足夠的續航力。

### 📅 排程智慧校正
* **全自動循環：** 放電至 15% → 充電至 100% → 靜置 1 小時 → 降回設定限制。
* **彈性排程：** 可根據每月固定日期或每週時間間隔設定例行程式。
* **智慧續傳：** 若中途拔除電源，校正會自動暫停，並在重新連線後恢復。

### 🌡️ 安全防護
* **過熱保護：** 當電池溫度超過指定閾值時，自動暫停充電。

### 📊 記錄與監控
BattOpt 提供持續性的記錄，協助您追蹤健康趨勢：
* **每日記錄：** 記錄健康百分比、循環次數與剩餘電量。
* **校正記錄：** 完整紀錄所有自動化校正嘗試的歷史。

### 🌻 優異相容性
| 組件 | Intel Macs | Apple Silicon (M1/M2/M3/M4) |
| :--- | :--- | :--- |
| **GUI** | macOS 11+ | macOS 11+ |
| **CLI** | OS X 10.6+ | macOS 11+ |
> *備註：完整支援 macOS 27 Golden Gate。*

---

## 💎 免費版 vs. Pro 專業版

所有使用者在安裝後皆可立即享有 **30 天的 Pro 功能免費試用期**，無需信用卡即可開始。

| 功能 | 免費版 | Pro 專業版 |
| :--- | :---: | :---: |
| **充電限制器** (上限/下限) | ✅ | ✅ |
| **手動校正** | ✅ | ✅ |
| **排程校正** | ✅ | ✅ |
| **Bootcamp 與重啟支援** | ✅ | ✅ |
| **過熱保護** | ✅ | ✅ |
| **闔蓋模式支援** | ❌ | ✅ |
| **區域感知** (居家/工作/旅行) | ❌ | ✅ |
| **智慧續傳校正** | ❌ | ✅ |

### 🚀 升級至 BattOpt Pro
釋放 MacBook 電池管理的完整潛力。
**[點此透過 Polar 購買並啟用 Pro](https://buy.polar.sh/polar_cl_6lBz0uWJ9HA3a3tyFR1op9x6WBNTqSoqF8tge0XNcgu)**
> *備註 1：購買前請先利用試用期確認所有功能符合您的預期。*<br>
> *備註 2：每張授權最多可在兩台 MacBook 上啟用。啟用後，無法將授權轉移至其他 MacBook。*
---

## 🚀 安裝方式

### 直接下載
從 [Releases 頁面](https://battopt.buddha-path.top/latest.html) 下載最新的 `.dmg` 安裝程式。

### 適用於 OS X 10.9 - macOS 10.15 使用者（僅支援命令列介面 CLI，所有 Pro 專業版功能現已全面免費解鎖）
```bash
curl -sSL "https://raw.githubusercontent.com/js4jiang5/BattOpt/main/install.sh" | bash
```

### 針對 OS X 10.6 - 10.8 使用者（僅限命令列介面 CLI，所有專業版功能現已免費解鎖）
由於 OS X 10.6 - 10.8 不支援 `curl` 所需的現代 TLS 1.2 連線，請使用離線安裝包進行手動安裝：
1. 下載 [`BattOpt_10.6-10.8.zip`](https://github.com/js4jiang5/BattOpt/releases/latest/download/BattOpt_10.6-10.8.zip)
2. 解壓縮檔案，開啟「**終端機**」（Terminal），切換至解壓縮後的資料夾，並執行安裝程式：
```bash
cd ~/Downloads/BattOpt_10.6-10.8
bash ./install.sh
```

---

## ⚙️ 安裝後設定

為確保 BattOpt 運作正常，請調整以下 macOS 系統設定：

### 1. 停用系統內建優化
避免與 macOS 原生電池管理衝突：
* 前往 **系統設定 > 電池 > 電池健康度**。
* 點擊 **ⓘ** 圖示，將「**最佳化電池充電**」切換為 **關閉**，若為 macOS 26.4 以上將「**充電上限**」設定為為 **100%**，

### 2. 通知設定
確保您能成功收到狀態警示：
* **全系統：** 在 **系統設定 > 通知** 中啟用「鏡像輸出或共享螢幕時允許通知」。
* **CLI 使用者：** 前往 **系統設定 > 通知 > 工序指令編輯器 (Script Editor)**，將提示樣式設為「**提示框 (Alerts)**」。
* **GUI 使用者：** 建議將 BattOpt 的通知樣式設為「**提示框 (Alerts)**」以獲得最佳能見度。

## 💻 CLI 使用者快速入門 &nbsp;&nbsp;[(完整指令說明)](https://battopt.buddha-path.top/manual_tw#cli)
### ⚡ 基本控制
```
battopt limit 80 20      # 設定限制：80% 停止充電，20% 恢復充電
battopt limit disable    # 停用限制器，充電至 100%
battopt status           # 檢視目前電池狀態與生效中的限制
```
### 🔄 校正與手動電源管理
```
battopt calibrate        # 開始完整校正循環
battopt calibrate stop   # 取消進行中的校正
battopt discharge 50     # 強制放電至 50%
battopt charge 80        # 強制充電至 80%
```
### 📅 排程與區域 (Pro)
```
# 設定每月 6 號與 21 號的 21:30 進行校正
battopt schedule day 6 21 hour 21 minute 30 

# 透過 Wi-Fi SSID 定義「工作」區域並設定自定義限制
battopt zone work ssid "Office_5G" "Office_Guest"
battopt zone work limit 80 60
```
> *備註：以上指令可直接在 macOS 終端機輸入，或在 BattOpt GUI 的指令輸入框中使用。*
---

## 🤝 參與貢獻
歡迎任何形式的貢獻、問題回報 (Issues) 或新功能建議！請隨時查看 [Issues 頁面](https://github.com/js4jiang5/BattOpt/issues)。

---

## 📜 授權協議
本專案採用 MIT 授權協議。詳見 `LICENSE` 檔案。
> *備註：BattOpt 品牌名稱與標誌為專有資產，保留所有權利。*

## 📃 免責聲明
BattOpt 使用底層系統呼叫來管理您的 Mac 電池健康。雖然已在 M1 及較舊的 Intel MacBook 上經過廣泛測試，但本軟體仍以「現狀 (AS IS)」提供，不提供任何形式的保證，也不保證能支持未來的 macOS 版本。
使用 BattOpt 即表示您承認並同意自行承擔風險。開發者對於因使用本軟體而導致的任何硬體損壞或數據遺失概不負責。