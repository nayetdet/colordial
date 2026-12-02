# ColorDial

A hands-on RGB and HSI color mixer with live LCD feedback and a 25-pixel WS2812B matrix.

## Components

- ESP32 DevKit V1, 30-pin (DOIT or compatible)
- 3 × 10 kΩ linear potentiometers
- 1602A 16 × 2 LCD, 16-pin parallel interface
- 5 × 5 WS2812B RGB LED matrix
- SS12D00G4 3-pin SPDT slide switch

## Schematic

![ColorDial schematic](assets/schematic.png)

The editable KiCad project is in [`kicad/`](kicad/ColorDial.kicad_pro).

## Build and upload

This project uses PlatformIO. Required libraries are listed in `platformio.ini`.

```sh
pio run
pio run -t upload
pio device monitor -b 115200
```

The Makefile also provides `make build`, `make upload`, and `make monitor`.
