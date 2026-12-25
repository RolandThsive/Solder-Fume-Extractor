# Electronics and Program

Turn the dial, and a small ESP32 board sets the fan speed. That's all the electronics do, so the circuit is about as simple as it gets. This page covers the parts, the wiring and how to load the sketch.

[Back to the main README](../README.md) · [Printing and assembly](../CAD/STL%20Files/README.md)

<div align="center">

| The controls in CAD | The real thing, before the board went in |
| :---: | :---: |
| <img src="../Pictures/With%20Hardware/Assemblies/Sub-Sub-Assemblies/Solder%20Fume%20Extractor/Electronics_Panel_with_Controls.png" width="420"/> | <img src="../Pictures/Real%20Pictures/Solder%20Fume%20Extractor/Electronics_Housing_Inside.jpg" width="236"/> |

</div>

---

## Parts

| Qty | Part | Notes | Link |
| :---: | :--- | :--- | :---: |
| 1 | Arctic P14 Pro fan | 140 mm, 12 V, 4-pin PWM, draws up to 0.35 A | [Arctic](https://www.arctic.de/en/P14-Pro/ACFAN00313A) |
| 1 | Seeed Studio XIAO ESP32C3 | Reads the dial and controls the fan | [Seeed Studio](https://www.seeedstudio.com/Seeed-XIAO-ESP32C3-p-5431.html) |
| 1 | SparkFun BabyBuck 5 V | Buck converter, turns the 12 V into 5 V for the XIAO. SparkFun COM-21256, with the AP63357 chip | [Datasheet](Buck%20Converter%20SparkFun%20BabyBuck%205V/Datasheet%20AP63357.pdf) · [All files](Buck%20Converter%20SparkFun%20BabyBuck%205V) |
| 1 | Bourns 3590S-2-102L potentiometer | The speed dial: 10 turns, 1 kΩ | [Datasheet](../Documentations/Potentiometer%203590S-2-102L.pdf) |
| 1 | Toggle switch, ON-OFF-ON | RS PRO 206-6998 (Distrelec 304-18-536), with screw terminals. A plain ON-OFF switch works too | [Datasheet](../Documentations/Power%20Switch%20RS%20PRO%20206-6998.pdf) |
| 1 | DC jack, panel mount | 5.5 x 2.5 mm | [Drawing](../Documentations/dc_jack_5d5_2d5.jpg) |
| 1 | Panel LED, 12 mm, yellow | The 10-24 V kind, so it needs no resistor | |
| 1 | 12 V DC adapter | 1 A or more, 5.5 x 2.5 mm plug, centre positive | |

You'll also need some hook-up wire, a soldering iron, a multimeter, and 3M double-sided tape or nano tape.

---

## Wiring

<img src="Wiring_Diagram.png" alt="Wiring diagram. The DC jack feeds the power switch. After the switch, 12 V goes to the LED, the VIN pin of the BabyBuck and the fan. The BabyBuck gives the XIAO ESP32C3 5 V. The speed dial connects to 3V3, D0 and GND, and D5 goes to the fan's PWM pin." width="100%"/>

| From | To |
| :--- | :--- |
| DC jack + | Switch, middle terminal |
| Switch, one of the outer terminals | Fan pin 2 (+12 V), LED +, BabyBuck `VIN` |
| DC jack – | Fan pin 1 (GND), LED –, BabyBuck `GND`, dial terminal 1 |
| BabyBuck `5V` | XIAO `5V` |
| BabyBuck `GND` | XIAO `GND` |
| XIAO `3V3` | Dial terminal 3 |
| XIAO `D0` (GPIO 2) | Dial terminal 2, the wiper |
| XIAO `D5` (GPIO 7) | Fan pin 4 (PWM) |

- **Dial:** terminal 2 is at the back, 1 is in the middle and 3 is closest to the shaft.
- **BabyBuck:** the pin names are only printed on its back. Seen from the top, with the pins on the right and the big grey coil at the bottom, they are `EN`, `VIN`, `GND` and `5V`, from top to bottom. Leave `EN` unconnected.
- **Fan pin 3** reports the fan's speed. The sketch doesn't use it, so leave it unconnected.

> [!WARNING]
> - Check the BabyBuck's 5 V with a multimeter **before** you connect the XIAO. With `VIN` and `5V` swapped, the XIAO would get 12 V, and that would destroy it.
> - Wire the dial to `3V3`, never to 5 V. The XIAO's pins can't take more than 3.3 V.
> - Check which jack terminal is + before you solder.

> [!NOTE]
> Unplug the 12 V adapter before you connect USB, so the BabyBuck and your computer don't both feed the `5V` pin. [Seeed's guide](https://wiki.seeedstudio.com/XIAO_ESP32C3_Getting_Started/) also asks for a diode between an outside 5 V supply and that pin, with its cathode (the striped end) towards the XIAO.

---

## Where the boards go

Both boards fit at the LED end of the electronics housing, flat against the walls.

<img src="Boards_in_Housing.png" alt="The electronics housing, open and seen from above, with the DC jack, LED, switch and dial inside. The SparkFun BabyBuck, 15.9 x 13.2 mm, sits on the end wall next to the LED. The XIAO ESP32C3, 21 x 17.8 mm, sits on the long wall opposite the DC jack." width="100%"/>

> [!TIP]
> 3M double-sided tape or nano tape works well for sticking both circuits to the wall. Solder the wires first, because the tape covers the pin names on the back of the BabyBuck.

---

## Loading the sketch

1. Install the [Arduino IDE](https://www.arduino.cc/en/software).
2. Open **File > Preferences** and paste this into *Additional boards manager URLs*:
   ```
   https://espressif.github.io/arduino-esp32/package_esp32_index.json
   ```
3. Open **Tools > Board > Boards Manager**, search for `esp32` and install **esp32 by Espressif Systems**, version 3.0 or newer. The sketch uses `ledcAttach()`, which older versions don't have.
4. Open [`Solder_Fume_Extractor_Speed_Controller.ino`](Solder_Fume_Extractor_Speed_Controller/Solder_Fume_Extractor_Speed_Controller.ino).
5. With the 12 V adapter unplugged, connect the XIAO by USB-C. Use a cable that carries data, not a charge-only one.
6. Choose **Tools > Board > esp32 > XIAO_ESP32C3**, then pick its port under **Tools > Port**.
7. Press **Upload**.
8. Unplug USB, plug in the 12 V adapter and switch it on. The LED lights up and the dial sets the fan speed.

If the upload doesn't start, hold the **BOOT** button while you plug in USB, let go, and upload again.

---

## How the sketch works

Ten times a second, it reads the dial (0 to 4095), scales that to a fan speed between 6 % and 100 %, and sends it to the fan as a 25 kHz PWM signal.

You can change these values at the top of the file:

| Setting | Value | What it does |
| :--- | :---: | :--- |
| `PWM_PIN` | 7 | Pin that controls the fan (`D5`) |
| `POT_PIN` | 2 | Pin that reads the dial (`D0`) |
| `PWM_FREQ` | 25000 | PWM frequency in Hz. 25 kHz is what 4-pin fans expect, and it's too high to hear |
| `PWM_RES` | 8 | 8 bits, so 256 speed steps |
| `MIN_DUTY_PERCENT` | 6 | Slowest speed, with the dial all the way down |

Two things worth knowing:

- **Keep `MIN_DUTY_PERCENT` at 6 or more** if the fan should never stop. This fan is made to stop below 5 %, and the sketch rounds down, so 5 would really give about 4.7 %. If you'd like the bottom of the dial to stop the fan, set it to 0.
- **Full speed can come before the end of the dial.** The ESP32-C3 [reads up to about 2.5 V](https://github.com/espressif/arduino-esp32/blob/release/v3.3.x/docs/en/api/adc.rst) with this setting, and the dial goes up to 3.3 V, so the last turns may change nothing.

---

## If something doesn't work

| Problem | Check |
| :--- | :--- |
| Nothing happens and the LED is off | The adapter, the jack's polarity and the switch wiring |
| The LED is on but the fan doesn't turn | Fan pins 1 (GND) and 2 (+12 V), and that `MIN_DUTY_PERCENT` isn't set below 6 |
| The fan always runs at full speed | The wire from `D5` to fan pin 4, and that the sketch is loaded. Without a signal, a PWM fan runs flat out |
| The dial works backwards | Swap the wires on dial terminals 1 and 3 |
| The speed jumps around | The solder joints on the dial, especially terminal 2 |
| The XIAO won't start or take an upload | Turn the dial up a little and try again. It's wired to GPIO 2, which the chip also checks when it starts |
