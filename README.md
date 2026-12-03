# Whack-A-Mole
An arcade-style Whack-A-Mole game built on the TRIOE ESP32-S3 microcontroller. The game plays out on a round LCD display and is controlled with six push buttons split into a left and a right controller. A separate header file provides the text styling for a more arcade-like look.

<p align="center">
  <img src=https://github.com/user-attachments/assets/923cd0e2-0859-458f-84c3-efffb8ed7be8
alt="Project cover" width="100%">
</p>

<p align="center">
  <a href="https://trioe.dev"><img src="https://img.shields.io/badge/Microcontroller-ESP32--S3-blue"></a>
  <a href="https://shopee.ph/1.28-Inch-TFT-LCD-Round-Screen-Display-Module-GC9A01-Small-Screen-240x240-4-Wire-SPI-Interface-i.968964316.52119335063"><img src="https://img.shields.io/badge/Display-Round%20LCD-orange"></a>
  <a href="https://en.wikipedia.org/wiki/Push-button"><img src="https://img.shields.io/badge/Input-6%20Push%20Buttons-green"></a>
  <a href="https://en.wikipedia.org/wiki/Whac-A-Mole"><img src="https://img.shields.io/badge/Game-Arcade%20Style-red"></a>
</p>

---

## Features

- **Arcade Gameplay:** A Whack-A-Mole game that runs entirely on the TRIOE ESP32-S3.
- **Round LCD Display:** The game is shown on a round display that plugs straight into the proto-board.
- **Dual Controllers:** Three push buttons for the right hand and three for the left hand.
- **Arcade Text Design:** An additional header file gives the on-screen text a retro arcade look.
- **Proto-board Build:** Display and buttons are mounted on TRIOE proto-boards, so no custom PCB is needed.
- **Expandable Platform:** A starting point for more games and embedded-system projects.


---

## Getting Started

### 1. Gather Parts

| Component | Notes |
|---|---|
| TRIOE ESP32-S3 microcontroller | Main controller |
| TRIOE proto-boards | Hold the push buttons and the display |
| Round LCD display | Shows the game |
| Push buttons (x6) | 3 for the right controller, 3 for the left controller |
| Male and female pin headers | For soldering and plugging in the display |
| Jumper wires | For connecting the buttons and display |

### 2. Build the Hardware

<details>
<summary><b>Step-by-step assembly (click to expand)</b></summary>

1. **Prepare the components.** Lay out everything from the parts list above.
2. **Solder the pin headers and push buttons.** Solder the required male and female pin headers onto the TRIOE ESP32-S3. Make sure the joints are secure and there are no solder bridges between adjacent pins. Then solder the push buttons onto the proto-boards. Check how the pins on the proto-board are connected first, so the buttons can be wired efficiently.
3. **Install the round LCD display.** Insert the round display into the female pin headers soldered onto the proto-board. Secure the proto-board in the gap between the ground female headers and the GPIO female headers.
4. **Connect the components.** Wire the push buttons and the round display to the TRIOE ESP32-S3 using the [pinout tables](#3-wiring--pinout) below. Check each connection before powering on.
5. **Check the assembly.** See the checklist below.
6. **Power and test.** Connect the TRIOE ESP32-S3 to a power source and turn it on. Verify that the LCD shows the game and that all the push buttons work.

</details>

**Assembly checklist**

- [ ] Pin headers are soldered straight, with no solder bridges
- [ ] Push buttons are soldered firmly onto the proto-boards
- [ ] Round LCD is fully seated in its female pin headers
- [ ] Proto-board is secured between the ground and GPIO female headers
- [ ] Wires are routed properly and connected to the assigned pins

### 3. Wiring & Pinout

**Round LCD display**

| Display Pin | TRIOE ESP32-S3 Pin | Purpose |
|---|---|---|
| VCC | VCC | Display Power |
| GND | GND | Ground |
| SCL | D4 | SPI Clock |
| SDA | D5 | SPI Data (MOSI) |
| DC | D6 | Data/Command Select |
| CS | D1 | Chip Select |
| RST | D2 | Reset |

**Right controller**

| Button | TRIOE ESP32-S3 Pin | Purpose |
|---|---|---|
| Button 1 | D42 & GND | Right hand button 1 |
| Button 2 | D41 & GND | Right hand button 2 |
| Button 3 | D40 & GND | Right hand button 3 |

**Left controller**

| Button | TRIOE ESP32-S3 Pin | Purpose |
|---|---|---|
| Button 4 | D7 & GND | Left hand button 1 |
| Button 5 | D8 & GND | Left hand button 2 |
| Button 6 | D9 & GND | Left hand button 3 |

> Each button connects one side to its pin and the other side to GND.

### 4. Upload the Code

**Requirements**

- [Arduino IDE](https://www.arduino.cc/en/software)
- ESP32 board support (Boards Manager → search **esp32** by Espressif Systems)
- A USB data cable
- The display library that matches your round LCD driver (install from **Sketch → Include Library → Manage Libraries**)

> `SPI` comes with the ESP32 board package.

> Keep both files in the same sketch folder so the main sketch can find the header file.

**Upload steps**

1. Open the main sketch in the Arduino IDE. Make sure the header file is in the same folder.
2. Under **Tools → Board**, select **ESP32S3 Dev Module**, and select the correct **Port**.
3. Click **Upload**. If it can't connect, hold the **BOOT** button while the upload starts.
4. Open **Tools → Serial Monitor** at **115200** baud to see status messages.

The pin assignments in the code match the [wiring tables](#3-wiring--pinout):

| Part | Pins in code |
|---|---|
| Round display (SPI) | `SCL = 4`, `SDA = 5`, `DC = 6`, `CS = 1`, `RST = 2` |
| Right controller | `42`, `41`, `40` |
| Left controller | `7`, `8`, `9` |

### 5. Power and Test

Connect the TRIOE ESP32-S3 to a power source and turn it on. The round display should show the game, and each push button should respond when pressed.

---

## How to Play

> Update this section with your own game rules.

1. Power on the kit and wait for the title screen.
2. Press any button to start.
3. Moles pop up on the display. Press the matching button to whack them.
4. Score as many points as you can before time runs out.

---

## Troubleshooting

| Problem | Fix |
|---|---|
| Display stays blank | Recheck the SPI wiring (D4, D5, D6, D1, D2) and make sure VCC and GND are connected. |
| Display is not seated properly | Re-insert the round display into the female headers so every pin makes contact. |
| A button does nothing | Check that one leg goes to the correct pin and the other to GND, and look for cold solder joints. |
| Several buttons trigger together | Look for solder bridges on the proto-board. |
| Text looks plain or won't compile | Make sure the additional header file is in the same folder as the main sketch. |
| Upload fails | Use a USB data cable and hold the **BOOT** button while the upload starts. |

---

## Customization

The kit is modular, so you can build on it for your own project.

| Area | What you can do |
|---|---|
| **Game Design** | Change the game speed, scoring, difficulty levels, and mole behavior in the main sketch. |
| **Text and Graphics** | Edit the additional header file to change the arcade-style fonts and screen text. |
| **Controls** | Remap the six buttons to different pins, or add more buttons for extra game modes. |
| **Display** | Swap in a different display as long as its pins and library are compatible with the wiring. |
| **Sound and Feedback** | Add a buzzer or LEDs for hit and miss feedback. |
| **Future Expansion** | Add high-score storage, extra games, or communication modules without redoing the main build. |

---

## Contributing

Pull requests are welcome for:

- New game modes and levels
- Display layouts and animations
- Additional controller options
- Code cleanup and optimization

---

*Created by YOUR_NAME.*
