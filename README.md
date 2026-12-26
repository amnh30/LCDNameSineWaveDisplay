# Name on an LCD, Sine-Wave Motion

Writes "Ahmed" to a 16x2 LCD and moves it across the display in a sine-like
pattern: the name steps along the top line, then along the bottom line, with a
row of custom characters trailing it.

## Hardware

- 16x2 character LCD in 4-bit mode, driven by the `HLCD` driver.
- Target: AVR ATmega32 at 8 MHz.

## Structure

- `main.c` — the movement loop: alternate top/bottom line every other step,
  advance the column by `OFFSET_VALUE` (3), clear and redraw.
- `HLCD_config.h`, `HLCD_interface.h`, `HLCD_private.h`, `HLCD_program.c` — LCD
  driver.
- `MDIO/` — DIO driver used by the LCD driver.
- `BIT_MATH.h`, `STD_Types.h` — copies at the project root.
- `.cproject`, `.project`, `.vscode/` — Eclipse AVR project files and editor
  settings.
- `WhatsApp Video ...mp4` — demo video.

## Build and run

```sh
avr-gcc -mmcu=atmega32 -DF_CPU=8000000UL -Os -I. -o main.elf main.c MDIO/MDIO_Program.c HLCD_program.c
avr-objcopy -O ihex main.elf main.hex
avrdude -c usbasp -p m32 -U flash:w:main.hex
```

## License

MIT, see [LICENSE](LICENSE).
