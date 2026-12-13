# CardConverter V2

CardConverter V2 adapts the 14-pin expansion port on the **M5Stack Cardputer ADV** and **Cardputer Zero** to a **Flipper Zero-style 18-pin GPIO header**. It breaks out SPI, UART, I²C, power and two additional GPIOs. A slide switch selects the onboard infrared receiver or the auxiliary header.

![CardConverter V2 component side with ADV and Zero GPIO numbers aligned above each header pin](docs/pinout.png)

[Full-size pinout](docs/pinout.png) · [Front](docs/front.png) · [Back](docs/back.png) · [PCB fabrication files](gerbers/)

## Using the IR receiver

1. Power off the Cardputer before connecting or removing the board.
2. Slide **S1** toward **IR ENABLE** (left in the diagram).
3. Configure your application to read the receiver on **GPIO3 for the ADV** or **GPIO26 for the Zero**.

The `GPIO3` marking beside the receiver follows the ADV pin numbering. With **IR DISABLE** selected, S1 routes that same host pin to **J2 pin 3** instead. The switch selects the signal path. The receiver stays connected to 3.3 V.

On the **Zero**, keep HAT_P0 and HAT_P1 in GPIO mode for the receiver and C3. If the board has no power, check the 5 V expansion output under **Settings → ExtPort** in the [M5Stack system image](https://docs.m5stack.com/en/compute/cardputerzero/usage).

## Flipper-style header (A1)

Read from left to right with the receiver on the right. Pin 1 is the square pad marked `5V`. The **EXT** column uses M5Stack's connector numbering. The two GPIO columns use the host's own numbering.

| A1 pin | Board label | Function | ADV GPIO | Zero GPIO | EXT pin |
| ---: | :--- | :--- | :---: | :---: | :---: |
| 1 | 5V | 5 V from the host | — | — | 6 |
| 2 | A7 | SPI MOSI | 14 | 10 | 9 |
| 3 | A6 | SPI MISO | 39 | 9 | 11 |
| 4 | A4 | SPI chip select | 5 | 7 | 13 |
| 5 | B3 | SPI clock | 40 | 11 | 7 |
| 6 | B2 | GPIO | 6 | 22 | 5 |
| 7 | C3 | GPIO | 4 | 23 | 3 |
| 8 | GND | Ground | — | — | 4 |
| 9 | 3.3 | 3.3 V from onboard regulator U2 | — | — | — |
| 10 | NC | Unconnected | — | — | — |
| 11 | GND | Ground | — | — | 4 |
| 12 | NC | Unconnected | — | — | — |
| 13 | TX | Accessory TX → host RX | 15 | 15 | 14 |
| 14 | RX | Accessory RX ← host TX | 13 | 14 | 12 |
| 15 | SDA | I²C data | 8 | 2 | 8 |
| 16 | SCL | I²C clock | 9 | 3 | 10 |
| 17 | NC | Unconnected | — | — | — |
| 18 | GND | Ground | — | — | 4 |

Check the accessory's pinout, voltage requirements and software support before connecting it. Pins 10, 12 and 17 are unconnected, so accessories that need SWD or iButton on those pins will lack those signals.

The board connections come from the [front copper layer](gerbers/CARD_CONVERTER_V2-F_Cu.gtl). Host assignments follow M5Stack's [Cardputer-Adv](https://docs.m5stack.com/en/core/Cardputer-Adv) and [CardputerZero](https://docs.m5stack.com/en/CardputerZero) EXT tables. The diagram and tables describe design routing. Physical operation with individual accessories still needs verification.

## Auxiliary header (J2)

Viewed from the component side as shown above, the square pad at the top right of J2 is pin 1. The SPI and C3 connections share signals with A1.

| Left pin | Signal | Right pin | Signal |
| ---: | :--- | ---: | :--- |
| 2 | Ground | 1 | 3.3 V |
| 4 | C3 (A1 pin 7) | 3 | ADV GPIO3 / Zero GPIO26 with IR disabled |
| 6 | SPI clock (A1 pin 5) | 5 | SPI MOSI (A1 pin 2) |
| 8 | SPI MISO (A1 pin 3) | 7 | Unconnected |

## PCB fabrication

The **84.4 × 16.5 mm** board has two copper layers and 4 mm corner radii. The [gerbers](gerbers/) directory contains the KiCad 10.0.5 manufacturing export, including both copper layers, masks, silkscreens, paste layers, the board outline, plated and non-plated drill files, and two drill maps.

To make a fabrication ZIP from a local clone, run this command from the repository root.

```sh
git archive --format=zip --output=CardConverter-V2-Gerbers.zip HEAD:gerbers
```

The two `*-drl_map.gbr` files are reference drawings. Use the `.drl` files for drilling. The editable KiCad project, schematic, bill of materials and placement files are not included.

![CardConverter V2 bare PCB viewed from the back](docs/back.png)
