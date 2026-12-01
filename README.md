# Portable ECG Prototype

A KiCad design for a single-channel ECG front end with an ADC, microcontroller and display.

> **Status: work in progress.** Schematic and PCB layout only. Not yet built, simulated or tested.
>
> **Safety:** this is an educational project, not a medical device. Do not connect it to a person.


<img width="1920" height="1080" alt="{E97A96EC-4AFD-42BA-A249-12A02BED319C}" src="https://github.com/user-attachments/assets/9e69041a-0498-4976-b0e9-9dcd22f51403" />
<img width="873" height="709" alt="{CDE62E0F-A134-419C-9846-56EECBD26453}" src="https://github.com/user-attachments/assets/8bd0fa2e-9667-4ddb-8417-a996fba6c8d8" />
<img width="1009" height="728" alt="{A7A928F9-771C-421A-BA6C-66C2A570F527}" src="https://github.com/user-attachments/assets/8adaff02-d37f-46b2-b24a-a5b361a7c4e9" />

## Overview

The goal is to amplify and filter a small ECG signal, digitise it, and show it on a screen. This project covers analog front-end design, active filtering, mixed-signal interfacing and PCB layout.

## Signal Chain

```
Electrodes -> Instrumentation amp -> High-pass -> Low-pass -> AC coupling + 1.65 V bias -> ADS1115 -> ESP32-C3 -> Display
```

| Stage | Parts | Calculated value |
|---|---|---|
| Instrumentation amplifier | U8, U1, U2 | gain ≈ 101 |
| 2nd-order Sallen-Key high-pass | U3 | cutoff ≈ 0.48 Hz, gain ≈ 1.59 |
| 2nd-order Sallen-Key low-pass | U4 | cutoff ≈ 130 Hz, gain ≈ 1.85 |
| Output coupling and bias | C1, R18, R19 | AC coupled, centred on 1.65 V |
| **Total passband gain** | | **≈ 296** |

These are hand calculations from ideal component values, not measurements.

## Hardware

| Part | Role |
|---|---|
| 5 × OPA121 | Analog front end, ±5 V supply |
| ADS1115 module | 16-bit ADC, powered from 3.3 V, input on A0 |
| ESP32-C3-DevKitM-1 | Microcontroller |
| ILI9341 SPI TFT (320 × 240) | Display |
| 3.5 mm audio jack | Electrode input |
| 3-pin JST XH connector | Power input |

### Passive components

| Value | Quantity | References |
|---|---|---|
| 2.2 kΩ | 1 | R2 |
| 5.9 kΩ | 1 | R12 |
| 8.45 kΩ | 1 | R16 |
| 10 kΩ | 10 | R1, R3–R7, R13–R15, R17 |
| 100 kΩ | 4 | R8, R9, R18, R19 |
| 330 kΩ | 2 | R10, R11 |
| 100 nF | 11 | C4, C6–C15 |
| 150 nF | 1 | C5 |
| 1 µF | 2 | C2, C3 |
| 10 µF (non-polarised) | 1 | C1 |

## Connections

### Power (J3)

| Pin | Net |
|---|---|
| 1 | +5 V |
| 2 | −5 V |
| 3 | GND |

### Electrode input (J2)

| Contact | Connection |
|---|---|
| Tip | Signal input, through 10 kΩ (R4) |
| Ring | Signal input, through 10 kΩ (R5) |
| Sleeve | GND (reference) |

### ESP32-C3

| GPIO | Connected to |
|---|---|
| IO0 | Display MISO |
| IO1 | Display CS |
| IO2 | Display RESET |
| IO3 | Display D/C |
| IO4 | Display and SD clock |
| IO5 | Display and SD MOSI |
| IO6 | ADS1115 SDA |
| IO7 | ADS1115 SCL |
| IO10 | SD card CS |

## Files

| File | Contents |
|---|---|
| `ECGprototype.kicad_pro` | KiCad project |
| `ECGprototype.kicad_sch` | Schematic |
| `ECGprototype.kicad_pcb` | PCB layout |

Created with KiCad 9. Firmware has not been written yet.

## Known Issues

- [ ] PCB: C11 is not routed to +5 V
- [ ] PCB: the R18/R19 bias midpoint is not fully routed to the ADC input
- [ ] High gain before the high-pass filter: electrode offset may saturate the amplifiers
- [ ] No input clamping or reference-lead protection
- [ ] No series resistor or clamp at the ADC input
- [ ] SD card MISO is not connected
- [ ] OPA121 operation at ±5 V needs to be checked against the datasheet

## Roadmap

- [ ] Fix the open routing and pass ERC and DRC
- [ ] Simulate the frequency response
- [ ] Breadboard and test each stage with a small test signal
- [ ] Compare measured and calculated results
- [ ] Write the firmware (sampling and display)
- [ ] Revise the PCB and order it
