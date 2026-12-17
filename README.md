# FIDO2_USB_Security_Key_Hardware
## 🛠️ Project Overview
This project involves designing a 4-layer PCB using Altium Designer for the FIDO2_USB_Security_Key_Hardware. All components, footprints, schematics, and 3D models were custom-created and assembled with me. Schematic, PCB design, and testing of a custom. Covers high-speed differential routing, controlled impedance, and more Altium.
## ⭐ Function
A **FIDO2 / WebAuthn** hardware security key designed to protect online accounts from phishing attacks, password theft, and Man-in-the-Middle (MITM) attacks.
### 🔥 Key functions:
* **Passwordless Authentication:** Enables secure login without traditional passwords on compatible services (Google, GitHub, Microsoft, Facebook, etc.).
* **Two-Factor Authentication (2FA / U2F):** Acts as an additional physical security factor, ensuring only the key holder can access the account.
* **Phishing Resistant:** Uses public-key cryptography bound to the exact domain name of the website, preventing accidental logins on spoofed sites.
* **Plug & Play:** Connects directly via USB with no complex driver installation required on Windows, macOS, and Linux.
* **Physical User Presence:** Requires a direct touch/press on the device to authorize transactions, preventing malware from silently triggering authentication.
## 🛠️ Design Files 
### 🔹 Schematic: [Link Schematic](https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Hardware/FIDO2_USB_Security_Key_V1.0/Project%20Outputs%20for%20FIDO2%20USB%20Security%20Key/FAB.PDF)

### ✅ Over View Layer
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/OverView.png" />
</p>

### ✅ Top Layer
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/TopLayer.png" />
</p>

### ✅ Inner Layer 1
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/InnerLayer1.png" />
</p>

### ✅ Inner Layer 2
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/InnerLayer2.png" />
</p>

### ✅ Bottom Layer
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/BottomLayer.png" />
</p>

### ✅ 3D Model Top View
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/3DTopVIew.png" />
</p>

### ✅ 3D Model Bottom View
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/3DBottomVIew.png" />
</p>

### ✅ 3D Model Top View No Body
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/3DTopVIew_NoBody.png" />
</p>

### ✅ Fabrication
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/OverView_Fabrication.png" />
</p>

---

### ⚠️ Important Notes:
This repository contains **hardware design files only** (schematics, PCB layout, and fabrication outputs). The assembled PCB **will not function out of the box** until firmware is flashed onto the microcontroller.

### 🛠️ What You Need to Do to Make It Work

1. **Fabricate & Assemble:** Use the Gerber, NC Drill, BOM, and Pick-and-Place files to manufacture and assemble the board.
2. **Flash the Firmware:** Connect an external programmer/debugger to the onboard **SWD pins** (`SWDCLK`, `SWDIO`, `VDD_NRF`, `GND`) to flash compatible FIDO2 firmware (e.g., [OpenSK](https://github.com/google/OpenSK)).
3. **Configure Button/Presence:** Make sure the firmware matches your hardware configuration (e.g., physical button mapping for user presence confirmation and DFU mode).
4. **Test:** Plug the key into a USB port and verify that your OS recognizes it as a FIDO2/U2F security device.

🚀 Basic Usage Guide
1. Plug the FIDO2 USB Security Key into your computer's USB port.

2. Go to the Security / 2-Step Verification settings of the online account you want to protect.

3. Select Add Security Key.

4. Follow the browser prompts and touch/press the key when requested to complete registration.

---

## Output Files
- Link: https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/tree/main/Hardware/FIDO2_USB_Security_Key_V1.0/Project%20Outputs%20for%20FIDO2%20USB%20Security%20Key
### Gerber Files
- Link: https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/tree/main/Hardware/FIDO2_USB_Security_Key_V1.0/Project%20Outputs%20for%20FIDO2%20USB%20Security%20Key/Gerber

### Pick and Place Files
- Link: https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/tree/main/Hardware/FIDO2_USB_Security_Key_V1.0/Project%20Outputs%20for%20FIDO2%20USB%20Security%20Key/Generate%20Files

### Bill of Materials (BOM)
- Link: https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/tree/main/Hardware/FIDO2_USB_Security_Key_V1.0/Project%20Outputs%20for%20FIDO2%20USB%20Security%20Key/BOM
<p align="center">
  <img src="https://github.com/NguyennQuangMinh/FIDO2_USB_Security_Key/blob/main/Documents/Images/Design_images/BOM.png" />
</p>


