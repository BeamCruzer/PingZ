# 🤖 PingZ · ESP32 educational robotics controller

PingZ is a compact ESP32-WROOM-32 controller board developed during my electronics R&D internship at **StepSTEM**. It brings power management, display, audio, touch, microphone and servo connections together for educational robotics and EmoRobot-style projects.

![Assembled PingZ boards](images/assembled-boards.jpg)

## About PingZ

PingZ is the compact control board for an interactive educational robot. The ESP32-WROOM-32 coordinates a 1.3-inch OLED, an INMP441 digital microphone, a MAX98357A I²S audio output and two servo interfaces. A touch connector gives the robot a simple user input. Its single-cell Li-ion charging and management stage supports portable use, while the UART header provides programming and serial diagnostics.

The board was developed as a practical PCB design at StepSTEM, with attention to connector access, component placement and routing. The schematic and EasyEDA source in this repository provide the exact electrical connections. The photograph shows assembled prototypes.

## 📌 Features

- ESP32-WROOM-32 controller with UART programming interface
- Single-cell Li-ion battery charging and power management
- 1.3-inch OLED display interface
- MAX98357A I2S speaker amplifier connection
- INMP441 MEMS microphone connector
- Two servo headers
- Capacitive touch input connection
- Dedicated power distribution and peripheral connectors

## 🔌 Circuit diagram and PCB

[![PingZ schematic overview](images/schematic.png)](hardware/schematic.pdf)

[Full schematic](hardware/schematic.pdf) · [PCB artwork and 3D views](hardware/pcb.pdf) · [EasyEDA project source](hardware/PingZ_EasyEDA.epro2)

## 🧰 Hardware overview

| Block | Board interface | Use |
| --- | --- | --- |
| Main controller | ESP32-WROOM-32 | Runs application firmware and coordinates connected devices |
| Battery | Single-cell Li-ion charging and management circuit | Portable operation |
| Display | 1.3-inch OLED connector | Text and graphical feedback |
| Audio output | MAX98357A amplifier header | I2S audio output and speaker connection |
| Audio input | INMP441 MEMS microphone connector | Digital microphone input |
| Actuators | Two servo headers | Connect external servo actuators |
| User input | Capacitive touch connector | Touch-based interaction |
| Programming | UART interface | Firmware upload and serial debugging |

Check the schematic for connector pin order, voltage levels and exact signal assignments before connecting peripherals. The board uses connector-level interfaces, so confirm the matching module wiring before applying power.

## 🚀 Getting started

1. Open the [schematic](hardware/schematic.pdf) and identify the power input, programming header and peripheral connectors.
2. Inspect the [PCB artwork](hardware/pcb.pdf) for component placement and board orientation.
3. Connect a compatible 3.3 V USB-to-UART adapter to the UART programming interface. Cross TX and RX, and connect ground.
4. Confirm the battery polarity and supply voltage from the schematic before powering the board.
5. Upload firmware for the ESP32-WROOM-32 using Arduino IDE or ESP-IDF. Select the appropriate ESP32 Dev Module target and the serial port connected to the UART adapter.
6. Add peripherals one at a time, checking their supply voltage and connector pin order before use.

No PingZ-specific Arduino library or test sketch was present in the Drive project folder when this repository was prepared. Add application firmware and board-specific test sketches as they become available.

## 🧠 Project context

PingZ was designed as an educational electronics platform with accessible connections for display, audio, touch and actuation. The project work covered schematic interpretation, PCB design, component placement, routing considerations, assembly planning and prototype testing.

## 🙌 Author

**Spandan Choudhury** · Electronics R&D internship at StepSTEM · [@BeamCruzer](https://github.com/BeamCruzer)
