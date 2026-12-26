# Smart Automatic Street Light

An Arduino-based street light that saves energy by switching on only at night and brightening only when someone is nearby.

## Features
- Turns on at dusk and off at dawn using an LDR
- Stays dim at night to save power
- Goes to full brightness when an IR sensor detects movement
- Returns to dim 5 seconds after the last detection

## Components
| Part | Quantity |
|---|---|
| Arduino Uno | 1 |
| LDR (light sensor) | 1 |
| IR obstacle sensor module | 3 |
| LED | 3 |
| 220 Ω resistor | 3 |
| 10 kΩ resistor | 1 |
| Breadboard and jumper wires | as needed |

## Connections
| Component | Arduino pin |
|---|---|
| LDR and 10 kΩ junction | A0 |
| IR sensor 1, 2, 3 (OUT) | D2, D3, D4 |
| LED 1, 2, 3 (through 220 Ω) | D9, D10, D11 |
| IR sensor VCC / GND | 5V / GND |

LDR wiring: `5V -> LDR -> A0 -> 10 kΩ -> GND`. Connect each LED's short leg to GND.

## How It Works
| Condition | LED state |
|---|---|
| Daytime | Off |
| Night, no movement | Dim (about 20%) |
| Night, movement detected | Full brightness |

## How to Run
1. Build the circuit as shown above.
2. Open `smart_street_light.ino` in the Arduino IDE (let it create the sketch folder if asked).
3. Select **Arduino Uno** and the correct port, then upload.
4. Open the Serial Monitor at 9600 baud, note the readings in light and dark, and adjust `DARK_LEVEL` and `LIGHT_LEVEL`.

## Applications
Roads, parking areas, campuses, gardens and residential societies.

## Future Improvements
- Solar power with battery backup
- IoT monitoring with an ESP32
- Automatic fault detection for failed lamps
