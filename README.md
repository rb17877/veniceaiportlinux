<div align="center">
  <img src="./icon.png" alt="Venice AI Logo" width="120" height="120" />
  <h1>Venice AI Desktop for Linux (.deb)</h1>
  <p><b>Lightweight, fast, and native-feeling unofficial Linux desktop client for Venice AI.</b></p>

  [![Release](https://shields.io)](https://github.com)
  [![Downloads](https://shields.io)](https://github.com)
  [![Platform](https://shields.io)]()
</div>

---

## ✨ Why Use This App?

While Venice AI offers official apps for mobile devices, Linux users have been limited to browser tabs. This project wraps [Venice AI](https://venice.ai) into a dedicated, ultra-lightweight desktop application built with Rust/Tauri (via Pake).

* 🚀 **Ultra-Lightweight:** Uses a fraction of the RAM compared to Electron apps (~10 MB package size).
* 🔒 **Isolated Local Storage:** Your chat history and settings are stored locally inside the app, completely separate from your daily web browser.
* 🔄 **Always Up-to-Date:** Connects directly to Venice AI, meaning you get new AI models and features the second they launch.
* 🖥️ **Clean Distraction-Free UI:** No browser tabs, bookmarks, or extensions getting in your way.

---

## 📸 Preview

> *(Tip: Take a screenshot of the app running on your desktop, upload it to your repo as `preview.png`, and uncomment the line below!)*
> `![Venice AI Linux Preview](./preview.png)`

---

## 📥 Installation (Ubuntu / Debian / Linux Mint / Pardus)

### Option 1: GUI Install (Easiest)
1. Go to the [**Releases**](https://github.com) page.
2. Download the latest `.deb` file (`VeniceAI_..._amd64.deb`).
3. Double-click the downloaded file to install via your Software Center.

### Option 2: Terminal Install
Open your terminal and run the following commands to download and install the latest release:

```bash
# Download the latest .deb package
wget \$(curl -s https://github.com | grep "browser_download_url.*\.deb" | cut -d '"' -f 4)

# Install the package
sudo apt install ./VeniceAI*.deb
```

---

## 💾 Backing Up Your Chats

Since Venice AI stores all conversations locally on your device for privacy, remember to back up your chats before uninstalling or switching systems:
1. Open **Venice AI** → **Settings**.
2. Go to **Backup & Restore Chats** → **Backup** to save your encrypted `.venicebackup` file.

---

## ⚠️ Disclaimer

This is an **unofficial, community-driven wrapper** created for Linux users and is not affiliated with, endorsed, or supported by Venice AI. All trademarks and services belong to their respective owners.

---

<div align="center">
  If you find this project useful, please consider giving it a ⭐ <b>Star</b>!
</div>
