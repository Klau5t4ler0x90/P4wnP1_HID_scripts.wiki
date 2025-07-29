# 🧠 P4wnP1 HID Scripts Wiki

Welcome to the official Wiki for my custom P4wnP1 HID Scripts!

This project contains personalized payloads and scripts for [P4wnP1 A.L.O.A.](https://github.com/mame82/P4wnP1) — a powerful USB attack platform based on the Raspberry Pi Zero W.


## 🚀 Project Overview

- **P4wnP1 A.L.O.A.**: A modified Kali Linux image with a web interface, trigger automation, and versatile USB/network/HID/storage attack capabilities.
- **This repository**: Provides custom HID scripts, payloads, and example setups to quickly execute efficient Windows-targeted attacks.


## 🛠️ Installation & Setup

### 🔥 Flashing the Image
1. [Download the official image](https://github.com/mame82/P4wnP1-A.L.O.A.)
2. Flash the image to a microSD card (minimum 16 GB):
   - **Windows**: Use [Balena Etcher](https://etcher.io)
   - **Linux/macOS**:
     ```bash
     sudo dd if=image.img of=/dev/sdX bs=4M status=progress && sync
     ```

### 💡 First Access
| Connection Mode | IP Address        | Access Method                  |
|------------------|------------------|-------------------------------|
| USB/RNDIS        | http://172.16.0.1:8000 | Web UI via USB |
| Wi-Fi (AP Mode)  | http://172.24.0.1:8000 | SSID: `Ⓟ➃ⓌⓃ❶` |
| SSH              | `kali@172.16.0.1`, password: `kali` |

```bash
# Expand root filesystem
sudo raspi-config
# Go to: Advanced Options > Expand Filesystem
sudo reboot
