# Desk_Mate-App
# Desk Mate — Official Firmware & Desktop App

Welcome to the official repository for **Desk Mate**, a compact ESP32‑powered companion display with a 128x64 OLED screen. Desk Mate shows real‑time system stats, custom images, animations, and more — all controlled through a minimal, cyberpunk‑inspired desktop application.

This repository contains:

- 🟦 Official Desk Mate firmware (`.bin`)
- 🟩 `latest.txt` used by the app to check for updates
- 🟧 Desktop app for Windows and macOS (Electron)
- 🛠 Tools, documentation, and development resources

---

## 🚀 What is Desk Mate?

Desk Mate is a small, customizable display designed to sit on your desk and show:

- CPU and GPU usage  
- System temperatures  
- Real‑time clock  
- Media information  
- Custom images  
- Animations  
- And more features coming soon  

Everything is controlled through a **clean, black‑and‑white cyberpunk desktop app**.

---

## 🔄 Firmware Update System

The desktop app can:

1. Read `latest.txt` directly from GitHub  
2. Compare it with the installed firmware version  
3. Download the newest `.bin` file  
4. Flash the ESP32 via USB  

All updates are handled automatically, using GitHub as a free and reliable hosting service.

---

## 📥 Download the App

### Windows  
Available in the **Releases** section.

### macOS  
Available in the **Releases** section.

---

## 🔧 Updating the Desk Mate Firmware

1. Open the Desk Mate desktop app  
2. Connect your Desk Mate via USB  
3. Go to the **UPDATE** section  
4. The app will automatically check for new firmware  
5. Download the update  
6. Flash the ESP32  

---

## 🧩 Compiling the Firmware Manually

If you want to modify or compile the firmware yourself:

1. Open the `.ino` file in Arduino IDE  
2. Select your ESP32 board  
3. Export the binary:
