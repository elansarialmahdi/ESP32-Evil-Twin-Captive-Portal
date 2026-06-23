# 📡 ESP32 Evil Twin Captive Portal

> Real hardware implementation of an Evil Twin WiFi attack using ESP32 microcontroller with a captive portal for academic demonstration.

---

## 🎯 Project Overview

This project implements a **real Evil Twin attack** using an ESP32 chip. The ESP32 broadcasts a fake WiFi access point with a captive portal that captures credentials entered by victims — demonstrating the danger of connecting to unknown WiFi networks.

---

## 🛠️ Hardware Required

| Component | Details |
|-----------|---------|
| ESP32 | ESP32-D0WD-V3 or any ESP32 board |
| USB Cable | For power and programming |
| PC | Arduino IDE for uploading code |

---

## 📦 Software Required

| Tool | Purpose |
|------|---------|
| Arduino IDE | Code upload |
| ESP32 Board Package | Espressif Systems v3.x |
| Built-in Libraries | WiFi, WebServer, DNSServer |

---

## ⚙️ Installation

### Step 1 — Add ESP32 to Arduino IDE
Go to **File → Preferences** and add this URL:
https://raw.githubusercontent.com/espressif/arduino-esp32/gh-pages/package_esp32_index.json

### Step 2 — Install ESP32 Board
**Tools → Board → Boards Manager → search ESP32 → Install**

### Step 3 — Upload Code
1. Connect ESP32 via USB
2. Select **Tools → Board → ESP32 Dev Module**
3. Select **Tools → Port → COM7** (or your port)
4. Click **Upload**

---

## 🚀 How It Works
[Victim Phone]

|

| connects to "FreeWifi_Airport"

|

[ESP32 Fake AP 192.168.4.1]

|

| redirects all traffic (DNS Spoofing)

|

[Captive Portal Page]

|

| victim enters credentials

|

[Credentials Captured → Serial Monitor]

### Attack Flow
1. ESP32 broadcasts open WiFi **"FreeWifi_Airport"**
2. Victim connects thinking it's a free public WiFi
3. All DNS requests are redirected to `192.168.4.1`
4. Captive portal loads automatically on victim's device
5. Victim enters credentials → **captured and logged**

---

## 📋 Features

- ✅ Open WiFi AP broadcasting
- ✅ DNS spoofing (redirects all domains)
- ✅ Professional captive portal UI
- ✅ Real-time credential capture
- ✅ View credentials at `http://192.168.4.1/credentials`
- ✅ Success page after login (victim thinks they're connected)

---

## 🖥️ Serial Monitor Output

After uploading, open Serial Monitor at **115200 baud**:
Evil Twin AP Started!

SSID: FreeWifi_Airport

IP: 192.168.4.1

Server started!

View captured credentials at: http://192.168.4.1/credentials
=== CAPTURED CREDENTIALS ===

Username: testuser

Password: password123

---

## 📸 Screenshots

### Captive Portal on Victim Phone
![Portal](screenshots/portal_phone.png)

### Serial Monitor Capturing Credentials
![Serial](screenshots/serial_monitor.png)

### Credentials Page
![Credentials](screenshots/credentials_page.png)

### Phone Connected to Fake AP
![Connected](screenshots/connected_wifi.png)
---

## 🔒 Defense Against This Attack

| Attack Vector | Defense |
|--------------|---------|
| Fake AP | Only connect to known trusted networks |
| Credential theft | Never enter real credentials on unknown portals |
| DNS spoofing | Use encrypted DNS (DoH/DoT) |
| Open WiFi | Use VPN on public networks |
| Evil Twin | Check certificate warnings in browser |

---

## ⚠️ Disclaimer

This project is developed **strictly for academic and educational purposes** as part of a final year engineering project at EMSI. This tool demonstrates real cybersecurity vulnerabilities to raise awareness. **Never use this on real networks without explicit authorization.** Unauthorized use is illegal.

---

## 👨‍💻 Author

- **School:** EMSI
- **Year:** 2025-2026  
- **Project Type:** PFA (Projet de Fin d'Année)
- **Hardware:** ESP32-D0WD-V3

---

## 📚 References

- [ESP32 Arduino Documentation](https://docs.espressif.com/projects/arduino-esp32/en/latest/)
- [DNSServer Library](https://github.com/espressif/arduino-esp32/tree/master/libraries/DNSServer)
- [Evil Twin Attack — IEEE](https://ieeexplore.ieee.org/document/8470897)
- [WiFi Security Best Practices](https://www.wi-fi.org/discover-wi-fi/security)