# FINIX TERMINAL

**Finix Terminal — A multifunctional command-line interface for Windows, built with Python.**

Finix Terminal is a custom Windows CLI environment that provides useful tools for file management, system information, networking, web access, QR generation, camera access, and more.

## ✨ Features

- **File Management** — Create, edit, view, open and delete files.
- **System Information** — Display CPU, GPU, RAM, disk and Windows information.
- **Network Tools** — Get local/public IP addresses, check Wi-Fi information and ping servers.
- **Web Tools** — Open websites, search Google, YouTube, TikTok and GitHub.
- **Local HTTP Server** — Host HTML files locally.
- **QR Generator** — Generate QR codes from links.
- **Camera Tool** — Capture photos using your webcam.
- **Text-to-Speech** — Convert text or TXT files into MP3 audio.
- **Display Information** — Check supported screen refresh rates.
- **Matrix Animation** — Terminal Matrix-style animation.
- **File Information** — View file size, extension and timestamps.
- **Data Storage** — Save terminal history and user data in JSON.

## 📦 Requirements

- Windows 10 / 11
- Python installed
- Internet connection for online features

## 🚀 Installation

**1. Clone the repository**

```bash
git clone https://github.com/acauntf09-png/Finix/
```

**2. Open the project directory**

```bash
cd Finix
```

**3. Install dependencies**

```bash
pip install -r requirements.txt
```

**4. Run Finix Terminal**

```bash
python "Finix.py"
```

## 💻 Commands

| Command | Description |
|---|---|
| `help` | Show available commands |
| `about` | About Finix Terminal |
| `version` | Show version |
| `cls` | Clear terminal |
| `exit` | Exit and save data |
| `nwf` | Create a new file |
| `edf` | Edit a file |
| `ls` | List Downloads files |
| `ls -a` | Show all files |
| `ls -f` | Show files only |
| `ls -dir` | Show directories |
| `getip` | Get IP addresses |
| `winfo` | Show Wi-Fi information |
| `ping` | Check network connection |
| `sysinfo` | Show system information |
| `cam` | Open camera |
| `makeqr` | Generate QR code |
| `tts` | Text-to-Speech |
| `mtrx` | Start Matrix animation |
| `save` | Save data |
| `whoami` | Set or display username |
| `infhz` | Display refresh-rate information |
| `web -yt` | Open YouTube |
| `web -git` | Open GitHub |
| `web -ggl` | Open Google |

More commands are available through `help`.

## 📁 Project Structure

```text
FINIX-TERMINAL/
│
├── Finix.py
├── requirements.txt
└── README.md
```

`data.json` is created automatically when terminal data is saved.

## ⚙️ Technologies Used

- Python
- Colorama
- Requests
- OpenCV
- Psutil
- QRCode
- Edge-TTS

## ⚠️ Disclaimer

This project is provided for educational and personal use.

Some features require an active internet connection, Windows system tools, or camera access.

Use network and file-management features responsibly. Only use tools and services on systems you own or have permission to access.

## 👨‍💻 Developer

**Developer:** Ers

**Project:** Finix Terminal

**Version:** 0.0.2

---

⭐ If you like this project, consider giving it a star on GitHub!

**FINIX TERMINAL — Your Windows, Your Terminal.**
