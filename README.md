#  Low-Cost Home Automation using ESP32

This project demonstrates a **low-cost home automation system** that allows users to control home appliances such as **lights and fans** using:
- **Wi-Fi (ESP RainMaker)**
- **Bluetooth (HC-05)**
- **IR Remote**
- **Manual Switches**
- **Voice Assistants (Google / Alexa)**

The system is designed to assist **elderly and handicapped people**, making daily life easier and saving valuable time.

---

##  Objectives
- Control appliances with voice commands, mobile apps, IR remote, and Bluetooth.
- Provide ease of access for handicapped and elderly people.
- Save time and make home automation affordable.

---

##  Features
- Control appliances via **Google Assistant** and **Alexa**.
- Works with **Bluetooth**, even without Wi-Fi.
- **IR Remote** control option.
- **Manual Switch override** for reliability.
- Real-time monitoring and feedback through **ESP RainMaker**.
- **Low-cost and scalable** design.

---

##  Components Used
1. ESP32 Dev Kit  
2. IR Receiver  
3. HC-05 Bluetooth Module  
4. 8-Channel 5V Relay Module  
5. Switches  

---

##  Circuit Connection
- GPIO **D23–D26, D18, D19, D21, D5** → Relay control  
- GPIO **D13, D12, D14, D27, D33, D32, D15, D4** → Manual switches  
- GPIO **D35** → IR Receiver input  
- HC-05 connected via **RX2 (GPIO16) / TX2 (GPIO17)**  
- Powered with a **5V 5A mobile charger**  

---

##  Source Code
- Includes code for: 
- **Main ESP32 program** integrating:
  - ESP RainMaker
  - Bluetooth
  - IR Remote
  - Manual Switches

➡️ [Full source code is available in the repository](./).  

---

##  Controlling Methods
1. **Google Assistant / Alexa** → Voice control via internet  
2. **ESP RainMaker App** → Real-time monitoring & control  
3. **Bluetooth (HC-05)** → Local control without Wi-Fi  
4. **IR Remote** → Appliance control with HEX codes  
5. **Manual Switches** → Direct relay control  

---

##  Applications
- Smart Lighting & Fan Control  
- Voice-Activated Assistants (Google/Alexa)  
- Smart Homes for Elderly/Handicapped People  
- Time-saving & energy-efficient automation  

---

##  Future Improvements
- Integration with **MQTT** for broader IoT compatibility  
- Mobile dashboard for enhanced control  
- Energy usage monitoring system  

---

##  Conclusion
This project proves that **low-cost home automation** can be achieved using an **ESP32 Dev Kit** and basic components. It enables control via **voice commands, Bluetooth, IR remote, switches, and IoT apps**, making smart homes accessible and affordable for everyone.

---
