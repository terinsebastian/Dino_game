🦖 Dino Game Simulator — ATmega328P & 128×64 I2C OLED
An embedded-system recreation of the classic Chrome offline dinosaur game, built using the ATmega328P microcontroller and an SSD1306 128×64 I2C OLED display. This project was developed as an S5 Embedded System Microproject for the Department of Electronics and Communication Engineering.
📋 Table of Contents
Overview
Features
Hardware & Components Required
Circuit Connections & Pinout
Software Dependencies
How to Run / Upload
Game Controls & Mechanics
Project Structure
References
🔍 Overview
The Dino Game Simulator demonstrates real-time interactive game logic on a bare-metal microcontroller. The ATmega328P reads player input, computes jump physics, generates randomized obstacles, detects collisions, tracks scores, and renders graphics to an I2C OLED display at ~60 FPS.
Project Objectives
Interface pushbuttons and an I2C OLED display with the ATmega328P.
Implement interactive game logic using Embedded C / Arduino framework.
Apply non-blocking frame timing, state transitions, obstacle movement, collision detection, and score tracking.
Demonstrate a practical, real-time microcontroller-based embedded system.
✨ Features
Smooth ~60 FPS Rendering: Uses non-blocking millis() frame timing (16 ms interval) for responsive input handling.
Custom Bitmap Sprite: 16×12 pixel Dino sprite stored in program memory (PROGMEM) to save SRAM.
Physics & Progressive Difficulty: Gravity-based jumping (JUMP_VELOCITY = -9.5, GRAVITY = 1.4) and increasing obstacle speed as your score climbs.
Randomized Obstacles: Cactus heights vary randomly using entropy seeded from a floating analog pin (A0).
Score & High Score Tracking: Displays live score during gameplay and preserves the session high score on the Game Over screen.
Button Debounce / Latch: Prevents accidental instant restarts when holding down the jump button on Game Over.
🛠 Hardware & Components Required
Component
Qty.
Function
ATmega328P Microcontroller IC
1
Main controller executing the game program
SSD1306 128×64 I2C OLED Display (OLED12864I2C)
1
Displays the dinosaur, obstacles, and score
16 MHz Crystal Oscillator (X1)
1
External clock source
22 pF Ceramic Capacitors (C1, C2)
2
Crystal load capacitors
10 kΩ Resistor (R1)
1
Pull-up resistor for the RESET pin
Pushbuttons
2
1× Reset button, 1× Jump/Start/Retry button
Regulated 5V Power Supply
1
Powers the circuit
100 nF Decoupling Capacitor
1–2
Reduces supply noise near the IC
Breadboard / PCB & Jumper Wires
—
Circuit assembly
Programmer (e.g., USBasp / Arduino-as-ISP)
1
Uploads firmware to the ATmega328P
🔌 Circuit Connections & Pinout
The schematic uses the standard ATmega328P minimal configuration (16 MHz crystal + 22 pF caps + 10 kΩ reset pull-up) connected to the SSD1306 OLED via hardware I2C.
1. SSD1306 I2C OLED (LCD1 — Address 0x3C)
OLED Pin
ATmega328P Pin
Arduino Pin
GND
GND
GND
VCC
VCC (5V)
5V
SCL
PC5 / ADC5 / SCL
A5
SDA
PC4 / ADC4 / SDA
A4
2. Pushbuttons
Function
Connection
Notes
RESET
PC6 / RESET — [Pushbutton] — GND
Pulled up externally via 10 kΩ resistor (R1)
JUMP / START / RETRY
PD2 / INT0 (D2) — [Pushbutton] — GND
Uses internal pull-up (INPUT_PULLUP); must be added if missing from base Proteus schematic
Note on the Base Schematic: In the original Proteus schematic (Dinogamediagram.pdf), the only pushbutton is wired to RESET. Connecting an additional pushbutton between D2 (PD2/INT0) and GND enables gameplay without altering any other wiring.
💻 Software Dependencies
Install the following libraries via the Arduino IDE Library Manager (Sketch → Include Library → Manage Libraries...):
Adafruit SSD1306
Adafruit GFX Library
Wire (built-in)
🚀 How to Run / Upload
Using Proteus Simulation
Open your Proteus schematic containing the ATmega328P, 16 MHz crystal, reset circuit, and OLED12864I2C.
Ensure a pushbutton is connected between PD2 (D2) and GND.
Compile the sketch in the Arduino IDE using Export Compiled Binary (Sketch → Export Compiled Binary) to generate the .hex file.
Double-click the ATmega328P in Proteus and load the generated .hex file.
Run the simulation and press the D2 button to play!
Using Physical Hardware
Assemble the circuit on a breadboard or PCB according to the pinout table above.
Open the source code in the Arduino IDE and select your board/programmer (e.g., Arduino Uno or ATmega328P via USBasp / Arduino as ISP).
Click Upload.
🎮 Game Controls & Mechanics
State
Action
Start Screen
Press the D2 button to start the game.
Playing
Press D2 to make the dino jump over incoming cacti.
Game Over
View your Score and Best score; press D2 again to retry.
📁 Project Structure
├── Dinocode.ino                                   # Main firmware source code
├── Dinogamediagram.pdf                            # Proteus circuit schematic
├── Dino_Game_Simulator_ATmega328P_Report_Formatted.pdf  # Microproject report
└── README.md                                      # Project documentation
📚 References
ATmega328P Microcontroller Datasheet — Microchip Technology
Adafruit SSD1306 & GFX Library Documentation — Adafruit Industries
AVR-GCC and avr-libc Documentation
