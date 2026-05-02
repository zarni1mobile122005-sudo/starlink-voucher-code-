# 🛡️ Village Portal Voucher Injector (ADB Mode)
> An automated brute-force simulation tool using Android Debug Bridge.

![Hacker Aesthetic](https://img.shields.io/badge/Aesthetic-Terminal_Green-black?style=for-the-badge)
![Platform](https://img.shields.io/badge/Platform-Termux_|_Android-orange?style=for-the-badge)

## 📌 How it works
This tool automates the process of entering voucher codes on local WiFi portals. It uses `adb shell input` to simulate physical typing and button clicking on your Android device.

## 🛠️ Setup Instructions
1. Enable **Developer Options** on your phone.
2. Turn on **Wireless Debugging**.
3. In Termux, connect via ADB:
   ```bash
   adb connect [Your_IP]:[Port]
