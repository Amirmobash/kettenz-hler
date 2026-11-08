# Arduino OLED Visitor Counter and Relay Lighting

<p align="center"><img src="docs/images/arduino-oled-visitor-counter-light-relay.svg" alt="Arduino room visitor entry exit counter with SSD1306 OLED and lighting relay concept" width="960"/></p>

<sub>Conceptual engineering illustration by Amir Mobasheraghdam; not a photograph of tested hardware.</sub>

## What the source does

Despite the repository name, `kettenzähle.ino` implements a **visitor / occupancy counter** using entry and exit sensor inputs. It displays an occupancy estimate on a 128×64 **SSD1306 OLED** and switches a relay for room lighting.

The relevant pin definitions in this sketch are:

| Signal | Arduino pin |
| --- | --- |
| Entry sensor | 2 |
| Exit sensor | 3 |
| Lighting relay | 5 |
| OLED | I²C, address 0x3C |

Another sketch (`ver2code.ino`) is included as a separate version and may differ. **Important:** the shown sketch increments counts when sensor inputs are LOW, with no source-evidenced debounce or tested timing guarantees. Validate sensor behavior and relay safety before use. The illustration does not certify the implementation.

Author: Amir Mobasheraghdam.
