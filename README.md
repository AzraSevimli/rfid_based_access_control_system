# 🔐 RFID-Based Access Control System (With Audio Feedback)

## 📌 Project Overview

This project is an **RFID-based access control system** built using an **RFID/NFC module**, RFID card, and keychain tags.

The system reads the unique ID (UID) of RFID cards/tags and compares them with predefined authorized IDs stored in the Arduino code.

* If the scanned UID matches an authorized ID → ✅ Access Granted
* If the scanned UID does not match → ❌ Access Denied

The system provides both **visual (LED)** and **audio (buzzer)** feedback for user interaction.

---

## ⚙️ How It Works

1. The RFID reader scans the card or keychain tag.
2. The UID of the scanned device is retrieved.
3. The system compares the scanned UID with the authorized UID stored in memory.
4. Based on the result:

### ✅ Authorized Access:

* Green LED turns ON
* Buzzer produces multiple short beeps:
  **“Beep Beep Beep”**
* Indicates successful authentication

### ❌ Unauthorized Access:

* Red LED turns ON
* Buzzer produces one long beep:
  **“BEEEEEP”**
* Indicates access denial

This creates a simple but effective authentication and feedback system.

---

## 🧰 Components Used

* Arduino Uno 
* RFID-RC522 (NFC/RFID module)
* RFID Card
* RFID Keychain Tag
* Green LED
* Red LED
* 2x 330Ω resistors
* Piezo Buzzer
* Breadboard
* Jumper wires

---

## 🔌 Technical Features

* SPI communication protocol (RFID module)
* UID extraction and comparison
* Conditional authentication logic
* Visual feedback via LEDs
* Audio feedback via buzzer
* Real-time access validation
* Embedded security logic implementation

---

## 🧠 System Logic

Scan Card → Read UID → Compare with Stored UID

IF UID == Authorized_ID:
    Green LED ON
    Short Beep Pattern
	
ELSE:
    Red LED ON
    Long Beep

## 🎯 Learning Outcomes

Through this project, I developed practical knowledge in:

* RFID/NFC communication
* SPI protocol usage
* Access control system logic
* Hardware-based authentication
* Buzzer tone control
* Embedded security implementation


