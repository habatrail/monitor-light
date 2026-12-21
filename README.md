# Monitor Light

Most monitor lights mount on top of the screen and cause glare. This setup uses short NeoPixel (WS2812B) strips mounted *under* the monitor in low-profile 3D-printed housings. A microcontroller drives the strips, and a small desktop app sets their colour temperature and brightness over USB serial.

## How it works

```
Desktop app (Python)  --USB serial, 115200 baud-->  Arduino Nano  -->  WS2812B strip
```

## Files

| File | What it is |
|---|---|
| `monitor_light_firmware/monitor_light_firmware.ino` | Arduino sketch (C++/FastLED) for the Nano. Open the folder in the Arduino IDE. |
| `monitor_light.py` | Python desktop app (Tkinter + ttkbootstrap) |

## Hardware

- Arduino Nano (or any board FastLED supports)
- WS2812B strip with 30 LEDs by default, data on **pin 6**
- A 5 V supply big enough for your strip (budget about 60 mA per LED at full white)
- The 3D-printed under-monitor housings

Change `NUM_LEDS` and `LED_PIN` at the top of the sketch to match your build.

## Firmware

Install the **FastLED** library, then upload the sketch. The Nano accepts newline-terminated text commands:

| Command | Meaning |
|---|---|
| `K4000` | Colour temperature in kelvin (2000–9000) |
| `B128` | Brightness (0–255) |
| `R255G180B100` | Set a raw RGB colour instead of a temperature |
| `S` | Report the current mode, kelvin and brightness |

Each command is answered with `ACK ...`, or with `ERR unknown: ...` if it wasn't recognised. You can test it with any serial monitor before using the app.

## Desktop app

```
python -m pip install pyserial ttkbootstrap
python monitor_light.py
```

It's a dark-themed window with:

- a serial port picker with **Refresh** and **Open/Close** buttons
- a **Colour Temperature** slider (2000–9000 K)
- a **Brightness** slider (0–255)

Slider changes are debounced so the serial line isn't flooded. The app saves your last port, kelvin and brightness to `cct_config.json` next to the script. If that port is plugged in at startup, it reconnects automatically and sends the saved settings. To turn that off, set `"auto_open": false` in the config.

## License

MIT. See `LICENSE`.
