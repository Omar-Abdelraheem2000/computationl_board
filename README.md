# Computational Board – Arduino Nano Digital Calculator / Math Game Board

A hand-held electronics board built around an **Arduino Nano** with **nine 7-segment digits**, a **3×4 mechanical keypad**,
**four operation switches (+, −, ×, R)** and indicator LEDs. Every digit is driven by its own **74HC595 shift register**, and
all nine registers are daisy-chained, so the whole display needs only three Arduino pins (Clock, Latch, Data).

Designed in **EasyEDA** (2026) by *omarabdelrahim* – **Ant TechWorks**.

## Features

- Arduino Nano controller (USB programmable)
- 9 × 7-segment digits, grouped as:
  - **4 input digits**
  - **3 result digits**
  - **2 score digits**
- 9 × 74HC595 shift registers in one daisy chain (3 control pins in total)
- 12 mechanical key switches arranged as a 3×4 keypad
- 4 toggle switches for the operations **+**, **−**, **×** and **R**, each with an indicator LED
- Push button (reset / action)
- DC barrel jack power input with on-board 5 V supply and power LED
- Decoupling capacitor at every shift register
- Optional separate 4×4 mechanical keypad module (8-pin connector)

## How It Works

1. Numbers are entered on the keypad and the operation is chosen with the toggle switches.
2. The Arduino Nano shifts the digit patterns out through the daisy-chained 74HC595 registers, then pulses **LATCH** so that
   all nine digits update at the same time (static drive, no multiplexing flicker).
3. The input, result and score digits show the entered numbers, the calculated result and the score.

```
Keypad + operation switches -> Arduino Nano -> CLK / LATCH / DATA -> 9x 74HC595 -> 9x 7-segment digits
```

## Schematic

The schematic is split into blocks: input digits, result digits, score digits, the 3×4 keypad, the operation switches
with LEDs, the Arduino Nano and the power supply.


## PCB Layout

| Top + bottom copper | Bottom layer |
|---|---|

## Optional 4×4 Keypad Module

A small separate keypad PCB with 16 mechanical keys and an 8-pin connector. It uses the standard 4×4 matrix scheme
(4 row lines + 4 column lines), shown below.

| Built module | Matrix principle |


## Author

**omarabdelrahim** – Ant TechWorks, 2026.
