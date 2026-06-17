# LED & Buzzer Circuit with Arduino

A simple Arduino project featuring three LEDs (blue, green, yellow) and a piezo buzzer, built and simulated in [Tinkercad Circuits](https://www.tinkercad.com/).

---

## 📸 Circuit Photo

<!-- Replace with your actual screenshot from Tinkercad -->
![Circuit Screenshot](https://github.com/user-attachments/assets/9c9f129a-b9c5-4369-8c98-6107343036fa
)

---

## 🔧 Components Used

| Component         | Quantity |
|------------------|----------|
| Arduino Uno       | 1        |
| LED (Blue)        | 1        |
| LED (Green)       | 1        |
| LED (Yellow)      | 1        |
| 220Ω Resistors    | 3        |
| Piezo Buzzer      | 1        |
| Breadboard        | 1        |
| Jumper Wires      | Several  |

---

## 🔌 Pin Connections

| Component        | Arduino Pin |
|-------------------|-------------|
| Blue LED (via resistor)   | D13         |
| Green LED (via resistor)  | D11         |
| Yellow LED (via resistor) | D9          |
| Buzzer (+)         | D7          |
| Buzzer (−)         | GND (breadboard rail) |

> ⚠️ *Update these pin numbers if they don't match your exact wiring — double check against your Tinkercad project.*

---

## 🚀 How to Run

1. Open the [Tinkercad project](https://www.tinkercad.com/) *(replace with your share link)*
2. Click **Start Simulation**
3. Watch the LEDs light up in sequence with buzzer tones

Or upload the code to a real Arduino:
1. Open `sketch.ino` in the [Arduino IDE](https://www.arduino.cc/en/software)
2. Select **Board:** Arduino Uno and the correct **Port**
3. Click **Upload**

---

## 📁 Project Structure

```
├── sketch.ino          # Arduino source code
├── assets/
│   └── circuit.png     # Tinkercad circuit screenshot
└── README.md
```

---

## 📄 License

This project is open source under the [MIT License](LICENSE).
