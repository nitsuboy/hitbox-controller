# Cheapbox

DIY arcade/hitbox controller built around Raspberry Pi Pico (RP2040) running GP2040-CE firmware.

## Overview

Cheapbox is a low-cost, fully customizable arcade controller designed for fighting games. Built with off-the-shelf components and 3D-printed parts, it prioritizes maintainability, repairability, and hackability. The design is inspired by Hit Box controllers and uses the GP2040-CE firmware for broad compatibility and easy configuration.

## Features

- **Low cost**: Built from affordable, easily sourced components
- **Maintainable**: All parts are replaceable; no proprietary components
- **Customizable**: Modify layout, add buttons, change screen size, redesign enclosure
- **GP2040-CE firmware**: Web-based configuration, multiple input modes, active development
- **Open hardware**: PCB files available for modification; adaptable to other RP2040 boards

## Bill of Materials

| Component | Quantity | Notes / Link |
|-----------|----------|--------------|
| Hotswap sockets | 12 | [AliExpress](https://pt.aliexpress.com/item/1005007232040760.html) |
| keyboard Switches | 12 | [AliExpress](https://pt.aliexpress.com/item/1005012203764118.html) |
| Raspberry Pi Pico (RP2040) | 1 | [AliExpress](https://pt.aliexpress.com/item/1005008714908011.html) |
| Keycaps | 12 | Source locally or print |
| Pushbuttons (for extra inputs) | 3 | Standard 6x6x*mm tactile |
| OLED 0.96" I2C (128x64) | 1 | [AliExpress](https://pt.aliexpress.com/item/1005011855265244.html) |
| M4 bolt + M5 binding barrel nuts | 4 sets | [AliExpress](https://pt.aliexpress.com/item/32836570358.html) |

### Raspberry Pi Pico USB-C Note

Cheap third-party Pico boards work well but have a known USB-C issue: the CC1/CC2 resistors are incorrectly placed, preventing USB-C-to-USB-C connections. Two fixes:

1. **Microsolder** the two 5.1kΩ SMD resistors to the correct pads
2. **Use a USB-C 5.1kΩ / 5V delivery adapter** (inexpensive and reliable)

Micro-USB Picos and properly designed RP2040 boards (e.g., Adafruit Feather RP2040, Pimoroni Pico) do not have this issue.

## Software

Runs [GP2040-CE](https://gp2040-ce.info/) — the standard firmware for DIY arcade controllers. Features:

- Web-based configurator (no flashing required for most changes)
- Multiple input modes (XInput, Switch, PS3/4/5, Keyboard, etc.)
- Macro support, SOCD cleaning, per-game profiles
- Active community and regular updates

Flash the latest `gp2040-ce.uf2` to the Pico via BOOTSEL mode, then configure at `http://gp2040-ce.local` or via USB.

## Build Guide

1. **Print enclosure parts** (STL files in `/stl` or `/models`)
2. **Assemble PCB** — solder hotswap sockets, OLED header, button headers
3. **Flash firmware** — put Pico in BOOTSEL, drag `gp2040-ce.uf2`
4. **Wire switches** — connect to hotswap sockets and extra button headers
5. **Mount OLED** — secure in front panel cutout
6. **Assemble case** — use M3 bolts and binding barrels
7. **Configure** — connect via USB, open web configurator

## Gallery

| Fusion 360 Render |
|-------------------|
| ![Fusion 360 render](./pictures/hit_(Assembly)_2026-Jun-24_01-31-15AM-000_CustomizedView14179613796.png) |

| Blender Render (with art) | Real Build |
|---------------------------|------------|
| ![Blender render](./pictures/hitbox.png) | ![Real build](./pictures/hitboz.png) |

*The renders show an acrylic top panel for artwork. Acrylic can be laser-cut or substituted with any 3mm sheet material. Since every part is parametric, you can adapt the design for different screen sizes, button layouts, or enclosure shapes.*

## Customization

The design is intentionally simple to modify:

- **Add buttons**: Extend the PCB matrix; GP2040-CE supports up to 24+ inputs
- **Change display**: Swap OLED for larger I2C/SPI displays (update firmware config)
- **Reshape enclosure**: Modify Fusion 360 / Blender files to fit your ergonomics
- **Alternative MCUs**: Port the PCB to other RP2040 boards (XIAO RP2040, Feather RP2040, etc.)
- **Artwork**: Laser-cut acrylic, print on vinyl, or paint directly on the top shell

## Contributing

Contributions welcome:

- PCB variations for other RP2040 boards
- Enclosure improvements (ergonomics, printability, mounting options)
- Build documentation and photos
- Firmware configuration profiles for specific games
- Translations

Open an issue or submit a pull request.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.

---

*Inspired by Hit Box and the GP2040-CE community. Built for the fighting game community.*