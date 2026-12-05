# MinnowBoard Turbot Quad Core KiCad Port

Port of the Intel-based MinnowBoard Turbot quad-core design to KiCad open-source EDA suite.

![MinnowBoard Turbot](https://software.intel.com/content/dam/develop/public/us/en/images/hardware/iot-minnow-turbot-16x9.png.rendition.intel.web.720.405.png)

## Overview

If I am not mistaken, the original project was created using Cadence tools. This project aims to port the MinnowBoard Turbot quad-core design by first creating complete schematics in KiCad format.

### Project Goals

- Port original Intel Atom-based schematics
- Create missing symbols for parts not included in KiCad library
- Migrate Atom E3845 Quad Core CPU symbol
- Full KiCad-compliant netlist export

## Symbol Creation List (Will be updated as needed)

| Part | Source | Status |
|------|--------|--------|
| Intel Atom E3845 | [Datasheet](https://www.mouser.mx/datasheet/2/612/atom-e3800-family-datasheet-1522396.pdf) | In progress |

## Pictures

![screenshot 1](/pictures/screenshot.jpg)
![screenshot 2](/pictures/screenshot_2.jpg)
![screenshot 3](/pictures/screenshot_3.jpg)
![screenshot 4](/pictures/screenshot_4.jpg)
![screenshot 5](/pictures/screenshot_5.jpg)
![screenshot 6](/pictures/screenshot_6.jpg)
![screenshot 7](/pictures/screenshot_7.jpg)
![screenshot 8](/pictures/screenshot_8.jpg)

## EDA Tools

- **KiCad** — Current design target with open-source EDA suite
- Original: Cadence (industry standard, transitioning to KiCad)

## License

MIT License - See [LICENSE](./LICENSE) file for details.
