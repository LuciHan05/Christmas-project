
# 🎄 ESP32 Christmas Project

![ESP32](https://img.shields.io/badge/ESP32-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-00979D?style=for-the-badge&logo=arduino&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=for-the-badge&logo=cplusplus&logoColor=white)

## 📖 About the Project

This project was developed as part of the **Tech Romania NGO**, with the goal of introducing middle school students to electronics, programming, and engineering through hands-on activities.

The project combines wireless communication, RGB lighting, mechanical movement, and music into an interactive Christmas-themed experience.

## 🚀 Features

- 🌐 **ESP-NOW Communication** — Real-time wireless synchronization with a central broadcast station.
- 🌈 **RGB Lighting** — Control of 10 individually addressable WS2812 LEDs.
- ⚙️ **DC Motor Control** — Speed regulation using PWM and a MOSFET module.
- 🦾 **Servo Motor Control** — Automated mechanical movements using an SG90 servo.
- 🎵 **Music Playback** — Christmas melodies generated using a passive buzzer.
- ⚡ **Non-blocking Programming** — All components operate simultaneously using `millis()`.

## 🛠️ Hardware Components

| Component | Description |
| :--- | :--- |
| GroundStudio Carbon V3 | ESP32-PICO-V3-02 microcontroller |
| WS2812 LED Strip | 10 addressable RGB LEDs, 5V |
| SG90 | Micro servo motor |
| DC Motor | Continuous mechanical rotation |
| XY-MOS | MOSFET control module |
| Passive Buzzer | Melody generation |

## 🔌 GPIO Configuration

| Component | ESP32 GPIO |
| :--- | :---: |
| RGB LED Strip | GPIO 13 |
| Servo Motor | GPIO 14 |
| DC Motor / XY-MOS | GPIO 25 |
| Buzzer | GPIO 26 |

## 📡 Wireless Communication

The project uses the **ESP-NOW protocol** to receive RGB values from a central broadcast station, allowing multiple devices to display synchronized colors in real time.

| Parameter | Value |
| :--- | :--- |
| Protocol | ESP-NOW |
| Wi-Fi Channel | 1 |
| Station MAC | 30:83:98:D2:95:6C |
| Update Rate | 10 Hz |
| Packet Size | 7 bytes |
| Packet Header | SAMX |

## 💻 Technologies Used

- C / C++
- Arduino IDE
- ESP32
- ESP-NOW
- FastLED
- Pulse Width Modulation (PWM)
- Embedded Systems
- Wireless Communication

## 📦 Installation

1. Install Arduino IDE.
2. Install the ESP32 board package.
3. Install the FastLED library.
4. Connect the hardware according to the GPIO configuration.
5. Upload the source code to the ESP32.
6. Power the components and enjoy the Christmas show!

## 🎯 Educational Purpose

The main objective of this project was to demonstrate how hardware and software can work together to create interactive experiences.

Through practical experimentation, I aimed to encourage young students to develop:

- Creativity and innovation
- Logical thinking
- Problem-solving skills
- Technical curiosity
- An interest in electronics and programming

## 🤝 Acknowledgements

Special thanks to **Tech Romania** for the opportunity to share my passion for technology and inspire younger students.

---

**Built with passion for technology, engineering, and education. ❤️**

🎄 Merry Christmas! 🎄
