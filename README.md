# BitCore-8: Bare-Metal 8-Bit AVR Microcomputer

Custom 2-layer through-hole PCB built around a standalone **ATmega328P-PU** running an 8-bit ALU, CPU status flag (`C`, `Z`, `V`), and real-time radix console.

![BitCore-8 3D Front Render](docs/3d-front.png)

**Status:** Hardware schematic, 2-layer PCB routing, DRC verification, and 3D renders complete. Physical bench soldering, flashing, and edge-case testing are next.

## Key Features
* **CALC Mode:** 8-bit arithmetic and bitwise operations (`ADD`, `SUB`, `AND`, `OR`, `XOR`, `NOT`, `SHL`, `SHR`) with live Carry/Borrow (`C`), Zero (`Z`), and Signed Overflow (`V`) flags.
* **BASE Mode:** Real-time byte inspection displaying Unsigned, Signed (`int8_t`), Hex, Octal, Binary, and ASCII simultaneously.
* **Minimal Bare-Chip Hardware:** Direct `ATmega328P-PU` clock, decoupling, reset pull-up, `I2C` OLED header, and 3 active-low tactile switches — no dev-board overhead.
* **Low-Footprint Firmware Plan:** Register-level AVR port control (`DDR`/`PORT`/`PIN`), non-blocking debouncing with long-press mode switching, and the lightweight `U8x8` text driver.

## Hardware & Pin Mapping

| Part | Component | Connection on ATmega328P (`U3`) | Notes |
| :--- | :--- | :--- | :--- |
| `U3` | `ATmega328P-PU` (DIP-28) | Pins `7`/`20` to `+5V`, `8`/`22` to `GND` | Core 8-bit MCU |
| `X1`, `C1`, `C5` | `16 MHz` crystal + `22 pF` caps | Pins `9` (`XTAL1`), `10` (`XTAL2`) | Load caps return to `GND` |
| `R1` | `10 kΩ` resistor | Pin `1` (`RESET#`) to `+5V` | External reset pull-up |
| `C2` | `100 nF` ceramic cap | `+5V` to `GND` | Supply decoupling |
| `C4` | `100 nF` ceramic cap | Pin `21` (`AREF`) to `GND` | Reference bypass |
| `OLED` header | `0.96"` `SSD1306` `I2C` OLED | Pin `27` (`PC4/SDA`), Pin `28` (`PC5/SCL`) | Check physical module pin order before powering |
| `SW2` (`UP`) | Tactile switch | Pin `24` (`PC1`) to `GND` | Active-low, internal pull-up |
| `SW5` (`OK`) | Tactile switch | Pin `25` (`PC2`) to `GND` | Active-low, internal pull-up |
| `SW6` (`DOWN`) | Tactile switch | Pin `23` (`PC0`) to `GND` | Active-low, internal pull-up |
| `H1` | 4-pin `5 V` UART/power header | `5V`, `GND`, Pin `2` (`PD0/RXD`), Pin `3` (`PD1/TXD`) | Cross-wire `RXD` to adapter `TX` and `TXD` to `RX` |

## PCB Views & Schematic
* **Angled 3D Render:** ![3D Tilted View](docs/3d-tilted.png)
* **Side 3D Render:** ![3D Side View](docs/3d-sideview.png)
* **2D Routed Layout:** ![PCB Layout](docs/2d-view.png)
* **Schematic Diagram:** ![Circuit Diagram](docs/Schematic.png)
* **Schematic Diagram PDF:** [View Schematic PDF](docs/Schematic.pdf)

## Repository Structure
* `docs/` — Exported schematic (`PDF`/`PNG`), 2D PCB layout, and 3D renders
* `hardware/` — EasyEDA Standard source backup, Bill of Materials (`bom.csv`), and Gerber fabrication archive (`gerber.zip`)
* `firmware/` — Embedded C / Arduino sketch source code

## Designed By
Furquan — Built with EasyEDA Standard.
