# DigiSpark Hardware Attack Lab

## 📌 Overview

This repository demonstrates a **practical lab experiment** using the **DigiSpark USB device** to simulate a **BadUSB hardware attack**.  
The objective is to **educate and raise awareness** about the risks of hardware-based threats.

⚠️ **Disclaimer**:  
This project is created for **educational and research purposes only**.  
Unauthorized use of this project may violate computer security laws.

---

## 🛠 Features

- Emulates a **BadUSB keystroke injection** attack.
- Launches a hidden/small CMD window.
- Demonstrates extracting saved Wi-Fi credentials.
- Sends results to a **remote webhook (Discord example)**.
- Uses DigiSpark’s onboard LED as a status indicator.

---

## 📂 Repository Contents

`├── attack.ino      # Main Arduino sketch`
`├── README.md       # Documentation`

---

## 🚀 Setup & Usage

### 1️⃣ Requirements

- **Hardware**: DigiSpark USB Development Board (ATtiny85)
- **Software**:
    - Arduino IDE
    - DigiSpark USB drivers & board support

### 2️⃣ Arduino IDE Setup

1. Open **Arduino IDE** → *File* → *Preferences*.  
2. In the *Additional Boards Manager URLs* field, add the DigiSpark package URL:  
https://raw.githubusercontent.com/ArminJo/DigistumpArduino/master/package_digistump_index.json
3. Go to **Tools → Board → Boards Manager**, search for **Digistump AVR Boards**, and install it.  
4. Finally, select:  **Tools → Board → Digistump AVR Boards → Digispark**.

### 3️⃣ Uploading the Script

1. Open `attack.ino` in Arduino IDE.
2. Compile & upload the script to DigiSpark.
3. Plug DigiSpark into a target system to simulate execution.

---

## 📖 Execution Flow

```
flowchart TD
    A[Plug DigiSpark] --> B[Device recognized as Keyboard]
    B --> C[Opens hidden CMD window]
    C --> D[Runs Wi-Fi credential extraction]
    D --> E[Stores results in temp directory]
    E --> F[Sends data to remote webhook]
    F --> G[LED On = Execution Complete]`
```


---

## 🎯 Educational Value

This lab demonstrates:

- The **risks of HID-based attacks**.
- How attackers can automate commands using USB devices.
- The importance of **endpoint security policies** and **USB restrictions** in organizations.

---

## ⚠️ Legal & Ethical Use

✅ Allowed for:

- Cybersecurity students & researchers
- Red team / penetration testing training
- Security awareness workshops

❌ Not allowed for:

- Unauthorized use against personal, corporate, or government systems