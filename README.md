<p align="center">
	<a href="https://battopt.buddha-path.top">
  		<img src="assets/logo/battopt-macOS-Default-128x128.png" width="128">
  	</a>
</p>

<h1 align="center">BattOpt</h1>

<p align="center">
  <b>Hybrid GUI/CLI interface</b><br>
  Works for both Intel & Apple Silicon Macbooks<br>
  Prevents macOS 27 from unexpectedly overriding your charge limit to 100%.<br>
  <b>Safeguarding both your MacBook and Android phone batteries simultaneously</b>
</p>

<p align="center">
  <a href="https://battopt.buddha-path.top">🌐 https://battopt.buddha-path.top</a> 
</p>


<p align="center">
  English | <a href="README_TW.md">中文</a> | <a href="README_JP.md">日本語</a> | <a href="README_KR.md">한국어</a> | <a href="README_ES.md">Español</a> | <a href="README_FR.md">Français</a> | <a href="README_DE.md">Deutsch</a> | <a href="README_IT.md">Italiano</a> | <a href="README_UA.md">Українська</a> | <a href="README_RU.md">Русский</a>
</p>

---

## 🛑 To whoever leaked my macOS 27 solution:

| |
| :--- |
| **Please stop!**<br>Every penny earned from **BattOpt** is donated to help people and animals in need, and nothing else. |

### 🌍 Snapshot &nbsp;&nbsp;[(More Snapshots)](https://battopt.buddha-path.top/manual.html)
**BattOpt** features a hybrid GUI/CLI design with location-based **Zone** settings to setup charge limits separately for Home, Work, and Travel. The latest release officially integrates the [Andish](https://github.com/js4jiang5/Andish) core, enabling you to remotely monitor and protect your Android phone battery directly from your Mac!
[![English GUI](assets/screenshots/en/gui-limit-home.png)](https://battopt.buddha-path.top/manual.html)

---

## 🌟 Key Features

### 🛠 Hybrid Interaction
* **Intuitive GUI:** A clean, native interface for easy monitoring and setup.
* **Robust CLI:** Full control via macOS Terminal for power users and automation.
* **Apple-Notarized:** Verified by Apple for security and compatibility.

### ⚡ Versatile Charge Limiter
* **Charge Limiter:** Upper and lower limits to prevent high-voltage stress and frequent micro charging.
* **Event-Triggered Logic:** Operates only when capacity changes, keeping CPU idle most of the time.
* **Sleep & Shutdown:** Limits remain active during sleep and shutdown (macOS 14.6 and earlier).
* **Bootcamp:** Limiter is started before user login, making it work even in Bootcamp.

### 📱 Cross-Platform Phone Monitoring ([Andish Ecosystem](https://github.com/js4jiang5/Andish)) 🚀 NEW!
Perfect for dual-wielding users who own both a Mac and an Android device. Leveraging powerful Wi-Fi ADB technology, you can link your phone's battery status seamlessly with your Mac's menu bar (Powered by the [Andish](https://github.com/js4jiang5/Andish) module. Please refer to Andish for WiFi ADB Prerequisite and post installation):
* **Remote Scheduled Logging:** Automatically fetches and tracks Android battery health, cycle counts, temperature, voltage, ASOC, and BSOH daily.
* **Phone Charge Limiter:** Remotely set a charging ceiling (20% - 100%) for your Android device to significantly prolong its battery lifespan.
* **Overheating Alerts:** Define a custom critical temperature threshold; your Mac will actively trigger voice announcements and system notifications if your phone overheats (ideal for preventing Samsung screen green-line issues induced by heat).
* **Smart Automation (LADB Linkage):** Integrates flawlessly with the phone's LADB and Bixby Routines to auto-enable wireless debugging when you connect to your home Wi-Fi. If BattOpt detects that LADB was accidentally left open on your device, the Mac daemon will remotely terminate it to save phone battery.

### 💻 Clamshell Mode
Convenient for users who use their MacBook as a desktop replacement.
* **Level 0:** Standard - Lid must be open for discharge or calibration.
* **Level 1:** Balanced - Allow discharge/calibration with the lid closed (external display will sleep).
* **Level 2:** Ultimate - External display stays active during discharge/calibration.

### 📍 Zone Awareness
Automatically switch charge limits based on your location (Home/Work/Travel).
* **Home/Work:** 🏠 Setup up to 4 WiFi SSIDs per zone to auto-switch charge limits.
* **Travel:** ✈️ A dedicated "loose" limit (e.g., 90%) for when you are on the go and need more capacity.

### 📅 Scheduled Smart Calibration
* **Full Cycle Automation:** Discharge to 15% → Charge to 100% → 1-hour rest → Discharge to limit.
* **Flexible Scheduling:** Setup routines based on fixed monthly days or weekday intervals.
* **Smart Resume:** Calibration automatically pauses if AC power is detached and resumes once reconnected.

### 🌡️ Safety
* **Overheat Protection:** Automatic charging suspension if the temperature exceeds specified threshold.

### 📊 Logging & Monitoring
BattOpt maintains persistent logs to help you track health trends:
* **Daily Log:** Records health percentage, cycle counts, and capacity.
* **Calibrate Log:** A dedicated history of all automated calibration attempts.

### 🌻 Superior Compatibility
| Component | Intel Macs | Apple Silicon (M1/M2/M3/M4) |
| :--- | :--- | :--- |
| **GUI** | macOS 11+ | macOS 11+ |
| **CLI** | OS X 10.6+ | macOS 11+ |
> *Note: macOS 27 Golden Gate is fully supported now.*

---

## 💎 Free vs. Pro

All users enjoy a **30-day free trial** of Pro features immediately after installation. No credit card required to start the trial.

| Feature | Free | Pro |
| :--- | :---: | :---: |
| **Charge Limiter** (Upper/Lower) | ✅ | ✅ |
| **Manual Calibration** | ✅ | ✅ |
| **Scheduled Calibration** | ✅ | ✅ |
| **Bootcamp & Reboot Support** | ✅ | ✅ |
| **Overheat Protection** | ✅ | ✅ |
| **Clamshell Mode Support** | ❌ | ✅ |
| **Zone Awareness** (Home/Work/Travel) | ❌ | ✅ |
| **Smart Resume Calibration** | ❌ | ✅ |

### 🚀 Upgrade to BattOpt Pro
Unlock the full potential of your MacBook battery management. 
**[Purchase & Activate Pro via Polar](https://buy.polar.sh/polar_cl_6lBz0uWJ9HA3a3tyFR1op9x6WBNTqSoqF8tge0XNcgu)**
> *Note 1: Please verify all features meet your expectations before purchase.*<br>
> *Note 2: Each license can be activated on up to two MacBooks. You cannot transfer a license to another MacBook after activation.*

---

## 🚀 Installation

### Direct Download
Download the latest `.dmg` installer from the [Releases Page](https://battopt.buddha-path.top/latest.html).

### For OS X 10.9 - macOS 10.15 users (CLI only, all Pro features are now unlocked and free)
```bash
curl -sSL "https://raw.githubusercontent.com/js4jiang5/BattOpt/main/install.sh" | bash
```

### For OS X 10.6 - 10.8 users (CLI only, all Pro features are now unlocked and free)
Because OS X 10.6 - 10.8 does not support modern TLS 1.2 connections for `curl`, please install manually using the offline package:
1. Download [`BattOpt_10.6-10.8.zip`](https://github.com/js4jiang5/BattOpt/releases/latest/download/BattOpt_10.6-10.8.zip)
2. Unzip the file, open **Terminal**, navigate to the unzipped folder, and run the installer:
```bash
cd ~/Downloads/BattOpt_10.6-10.8
bash ./install.sh
```
---

## ⚙️ Post-Installation Setup

To ensure BattOpt functions correctly, please adjust the following macOS settings:

### 1. Disable System Optimization
Avoid conflicts with native macOS battery management:
* Go to **System Settings > Battery > Battery Health**.
* Click the **ⓘ** icon, toggle **OFF** "Optimized Battery Charging" and set **Charge Limit** to **100%** for macOS 26.4 or higher.

### 2. Notification Configuration
To ensure you receive status alerts successfully:
* **System-wide:** Enable "Allow notifications when mirroring or sharing" in **System Settings > Notifications**.
* **For CLI Users:** Go to **System Settings > Notifications > Script Editor** and set the alert style to **Alerts**.
* **For GUI Users:** We recommend setting BattOpt notifications to **Alerts** for better visibility.

## 💻 Quick Start for CLI Users &nbsp;&nbsp;[(Full Usage)](https://battopt.buddha-path.top/manual#cli)
### ⚡ Basic Controls
```
battopt limit 80 20      # Set limits: stop at 80%, resume at 20%
battopt limit disable    # Disable limiter and charge to 100%
battopt status           # View current battery status and active limits
```
### 🔄 Calibration & Manual Power
```
battopt calibrate        # Start full calibration cycle
battopt calibrate stop   # Cancel active calibration
battopt discharge 50     # Force discharge to 50%
battopt charge 80        # Force charge to 80%
```
### 📅 Scheduling & Zones (Pro)
```
# Schedule calibration on the 6th and 21st at 21:30 every month
battopt schedule day 6 21 hour 21 minute 30 

# Define "Work" zone by Wi-Fi SSIDs and set custom limits
battopt zone work ssid "Office_5G" "Office_Guest"
battopt zone work limit 80 60
```
> *Note: These commands can be entered in the macOS Terminal or directly into the Command Input box within the BattOpt GUI.*
---

## 🤝 Contributing
Contributions, issues, and feature requests are welcome! Feel free to check the [issues page](https://github.com/js4jiang5/BattOpt/issues).

---

## 📜 License
Distributed under the MIT License. See `LICENSE` for more information.
> *Note: The BattOpt brand name and logo are proprietary assets. All rights reserved.*

## 📃 Disclaimer
BattOpt uses low-level system calls to manage your Mac's battery health. While extensively tested on M1 and older Intel MacBooks, it is provided "AS IS" without any warranty, and is not guaranteed to support future macOS versions.
By using BattOpt, you acknowledge that you are doing so at your own risk. The developer shall not be held liable for any hardware damage or data loss resulting from the use of this software.
