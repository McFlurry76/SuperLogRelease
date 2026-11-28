<div align="center">

<img src="docs/assets/superlog-banner.png" alt="Polarbites SuperLog: Official APK Releases and User Guide" width="880" />

<p>
  <strong>English</strong> | <a href="README.id.md">Bahasa Indonesia</a>
</p>

<p>
  <a href="https://github.com/McFlurry76/SuperLogRelease/releases/tag/v5.2.2"><img src="https://img.shields.io/badge/latest%20release-v5.2.2%20(Build%2016)-D9382B?style=flat-square" alt="Latest Release v5.2.2 Build 16" /></a>
  <a href="#system-requirements"><img src="https://img.shields.io/badge/Android-8.0%2B-16A34A?style=flat-square&logo=android&logoColor=white" alt="Android 8.0 and above" /></a>
  <a href="#user-modes-standard-vs-shizuku"><img src="https://img.shields.io/badge/root-not%20required-1B1B4D?style=flat-square" alt="Root Not Required" /></a>
  <a href="#user-modes-standard-vs-shizuku"><img src="https://img.shields.io/badge/Shizuku-optional-E8A020?style=flat-square" alt="Optional Shizuku Support" /></a>
  <a href="#supported-languages"><img src="https://img.shields.io/badge/languages-10%20supported-1B1B4D?style=flat-square" alt="10 Languages Supported" /></a>
  <a href="https://www.virustotal.com/gui/file/90CD2064DB85978F84415256C1D0541B9CD0E4B7B62F6A552CC8041D72858776"><img src="https://img.shields.io/badge/VirusTotal-2%2F66%20(64%20clean)-E8A020?style=flat-square&logo=virustotal&logoColor=white" alt="VirusTotal 2 of 66 Heuristic Flags, 64 Clean" /></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-475569?style=flat-square" alt="MIT License" /></a>
  <a href="https://t.me/forumdiskusitele"><img src="https://img.shields.io/badge/community-Telegram-1B1B4D?style=flat-square&logo=telegram&logoColor=white" alt="Telegram Community Forum" /></a>
</p>

<p>
  <a href="https://github.com/McFlurry76/SuperLogRelease/releases/download/v5.2.2/SuperLog_5.2.2.apk">Download v5.2.2 APK</a> |
  <a href="https://github.com/McFlurry76/SuperLogRelease/releases">All Releases</a> |
  <a href="#feature-overview">Features</a> |
  <a href="#how-to-install-and-use">How to Use</a> |
  <a href="#security-and-virustotal-notes">Security &amp; VirusTotal</a> |
  <a href="#credits-and-community">Credits</a>
</p>

</div>

---

**Polarbites SuperLog** is an Android phone performance monitor and adaptive floating overlay. It shows live FPS, CPU, GPU, RAM, battery temperature, screen refresh rate, and network speed without root access, automatically turns on when you launch a game, and saves separate session logs you can review or export anytime.

- **Latest Release:** `v5.2.2` (Build 16)
- **Direct APK Download:** [`SuperLog_5.2.2.apk`](https://github.com/McFlurry76/SuperLogRelease/releases/download/v5.2.2/SuperLog_5.2.2.apk) (`6.07 MB`)
- **All Versions & Changelogs:** [GitHub Releases](https://github.com/McFlurry76/SuperLogRelease/releases)

---

## Feature Overview

<p align="center">
  <img src="docs/assets/superlog-features-preview.png" alt="Polarbites SuperLog v5.2.2 feature showcase showing adaptive vertical and horizontal floating overlay, monitored metrics, and session reports" width="960" />
</p>

### What SuperLog Monitors

| Category | Metrics Included | User Highlights |
| :--- | :--- | :--- |
| **FPS & Display** | Live FPS, Screen Refresh Rate (`Hz`) | Tracks in-game frame rates and your active display refresh rate in real time. |
| **CPU & Thermal** | Total & Per-Core Load %, Clock (`MHz`), CPU Temp (`CPU_T`) | Shows processor load, frequency, and thermal status while gaming or testing. |
| **GPU** | GPU Load %, Clock (`MHz`), GPU Temp (`°C`), Memory, Thermal | Supports a wide range of phone chipsets with clean, readable formatting. |
| **RAM & Battery** | RAM Usage (% and `GB`), Battery Temp (`°C`), Charging Status | Helps spot thermal throttling and memory pressure during heavy apps. |
| **Network Speed** | Download (`DL`) and Upload (`UL`) Speed | Displays live network speed as a single combined row or split rows (`B/s` or `bps`). |

### Highlights in `v5.2.2`

- **Adaptive Vertical & Horizontal Overlay:** Drag the overlay near the top or bottom edge to switch into a slim 1-row horizontal strip (with horizontal bars and horizontal mini mode), or snap it to the left, right, or corners to return to a vertical stack.
- **Automatic Safe Screen Bounds:** Stays clear of notification bars and bottom gesture navigation inside regular apps, while letting you dock right up to the screen edge in fullscreen games.
- **Full Look Customization:** Toggle 20+ items, pick custom colors per metric, adjust background transparency and font size, tap to collapse into Mini Mode, or lock the widget position.
- **Auto Game Monitor:** Automatically launches the overlay and records a separate log when you open a game, pauses on screen-off or exit grace countdown, and lets you customize per-app game rules (`Auto`, `Always Game`, `Never Game`).
- **Session History, Live Charts & In-App Updates:** Review saved per-session logs, inspect live charts, save or upload reports, and check for newer APK releases directly inside the app.

---

## User Modes: Standard vs Shizuku

| Feature | Standard Mode (Default) | Shizuku Mode (Optional, No Root) |
| :--- | :--- | :--- |
| **Extra Setup** | None, works right after install | Pair optional Shizuku app |
| **CPU, RAM, GPU, Battery & Network** | Supported | Supported |
| **Auto Game Monitor & Session Logs** | Supported | Supported |
| **Live In-Game FPS & Extended CPU Heat** | Dependent on phone restrictions | Enhanced accuracy across devices |

---

## How to Install and Use

<p align="center">
  <img src="docs/assets/superlog-usage-guide.png" alt="Four-step SuperLog user guide: install APK, grant permissions, start monitoring, and save session logs" width="960" />
</p>

1. **Download & Install:** Download [`SuperLog_5.2.2.apk`](https://github.com/McFlurry76/SuperLogRelease/releases/download/v5.2.2/SuperLog_5.2.2.apk) and verify the checksum below. If you are upgrading from an older `v5.0.1` or `v3.5.5` build, uninstall the old app first (`v5.1.0+` uses a new Team2K release signing key).
2. **Allow Key Permissions:**
   - **Display over other apps:** Required to show the floating overlay over games.
   - **Usage Access:** Required only if you turn on **Auto Game Monitor**.
   - **Unrestricted Battery Usage:** Recommended so Android keeps logging uninterrupted during long games.
   - **Xiaomi / POCO HyperOS, OPPO, vivo / iQOO, Infinix Note:** Turn on **Autostart** and **Background Pop-up Windows** in App Info if the overlay does not appear when a game opens.
3. **Start Monitoring:** Tap **Start Logging** and **Show Overlay** manually, or enable **Auto Game**. You can also tap the **Shizuku** status badge anytime for guided setup without root.
4. **Review & Export Logs:** Open **Sessions** to save, share, or upload your per-session CSV reports.

---

## System Requirements

- **Minimum Android Version:** Android 8.0 or newer
- **Device Compatibility:** Tested across Android 8 through Android 16
- **Root Access:** Not required

---

## Supported Languages

`English` · `Bahasa Indonesia` · `简体中文` · `ภาษาไทย` · `Wikang Filipino` · `Tiếng Việt` · `日本語` · `한국어` · `العربية (RTL)` · `Русский`

---

## Security and VirusTotal Notes

### APK & Certificate Verification (`v5.2.2`)

| Item | Verified Value |
| :--- | :--- |
| **APK File** | `SuperLog_5.2.2.apk` (`6,363,811` bytes / `6.07 MB`) |
| **APK SHA-256** | `90CD2064DB85978F84415256C1D0541B9CD0E4B7B62F6A552CC8041D72858776` |
| **Signing Certificate** | `CN=Polarbites SuperLog, O=Team2K, L=Jakarta, ST=Jakarta, C=ID` |
| **Certificate SHA-256** | `c7aafb76c4cafc3db915157d4a59bb282168bba95af87fc01b5bba602c865cb3` |
| **VirusTotal Report** | [2 / 66 security vendors flagged (64 clean)](https://www.virustotal.com/gui/file/90CD2064DB85978F84415256C1D0541B9CD0E4B7B62F6A552CC8041D72858776) |

### Why VirusTotal Shows `2/66` and Play Protect Prompts Appear

On VirusTotal, **64 out of 66 security vendors report `SuperLog_5.2.2.apk` as clean**, while two generic heuristic scanners (`Google` and `Ikarus`) flag the APK (`Detected` / `Trojan-Spy.AndroidOS.Agent`). Because this app is distributed outside Google Play and uses special permissions needed for live overlay display, active game detection (Auto Game), network status display, optional log uploads, and in-app updates, automated scanners and Play Protect can show preventive warnings (false positives).

### Bypassing Play Protect & Phone Scanner Prompts

1. **Google Play Protect ("Harmful app blocked" / "Unknown app"):** Tap **More details**, then tap **Install anyway**. If the option is hidden, open Play Store > profile icon > **Play Protect** > Settings gear > temporarily turn off **Scan apps with Play Protect**, install the APK, and turn Play Protect back on afterward.
2. **Built-in Phone Scanner (Xiaomi / POCO HyperOS, vivo / iQOO):** Wait for the countdown, select **Install anyway** / **Ignore**, and exempt SuperLog from battery restrictions.
3. **Unknown Sources:** Enable **Allow from this source** for your browser or file manager.

---

## Credits and Community

- **Created by:** Beaugeste Raynard (Team2K / McFlurry76) for community use
- **Contributors:** `Ainggp`, `BudiMulyadi`, `Fahrul`, `Haisnbergg`, `JorianPonomareff`, `MichixGaming`, `RendiMulyadi168`, `Richieee29`, `SterbenJoker`, `~io`
- **Community Forum:** [t.me/forumdiskusitele](https://t.me/forumdiskusitele)
- **License:** [MIT License](LICENSE)
