# AIO Line — Suction Line-Follower Robot Control PCB

![AIO Line Cover Banner](assets/banner.png)

A compact **90 mm × 60 mm** Arduino Nano carrier PCB designed in **EasyEDA Pro** for high-speed suction-assisted line-following robots. The board integrates a **central circular cutout with four M3 mounting holes** specifically engineered to clear and mount a downforce EDF/suction fan directly through the chassis, alongside dual `TA6586` motor drivers, an 8-channel analog reflectance sensor header, regulated 5 V logic power, and reverse-polarity MOSFET protection.

---

## Hardware Specifications

| Parameter | Specification |
| --- | --- |
| **EDA Tool** | EasyEDA Pro |
| **Board Dimensions** | 90 mm × 60 mm with central circular suction-fan cutout & 4× M3 fan mounts |
| **Layer Stackup** | 2-Layer FR-4 (1.6 mm), 40 vias, 1 cutout slot region, 934 mm routed track length |
| **Routing & Parts** | 19 components, 31 nets, **0 unrouted** |
| **Controller** | Arduino Nano carrier (ATmega328P) |
| **Motor Drive** | 2× TA6586 DIP-8 bidirectional DC motor drivers + KF127-5.0-2P motor terminals |
| **Power & Protection** | KF127-5.0-2P power input, AOD403 TO-252 reverse-polarity P-MOSFET, GLC-1239 5 V DC-DC buck converter, 2× 470 µF + 2× 100 nF filtering |
| **Sensor & AUX I/O** | 11-pin female header (`OS`) for 8-channel analog IR array + 3-pin `AUX` header (fan ESC / telemetry) + 2× status LEDs |
| **Validation Status** | **Fully built, tested, and track-proven** |

---

## System Architecture

![AIO Line Hardware Block Diagram](assets/block-diagram.png)

---

## Key Design Decisions & DFM Highlights

- **Co-Designed Mechanical & Electrical Packaging:** Routing around a central circular fan aperture places the suction fan at the robot's center of pressure without sacrificing trace clearance or requiring a stacked two-board harness.
- **Clean Analog/Power Partitioning:** The 8-channel analog reflectance sensor bus (`OS`) routes along the top edge away from the bottom-corner `TA6586` motor outputs to minimize PWM switching noise on ADC readings.
- **Reverse-Polarity Guard:** An `AOD403` P-channel MOSFET on the main battery input protects the buck converter, Arduino Nano, and motor drivers from accidental battery reversal with minimal voltage drop.
- **Iterative Family Roadmap:** Successor revisions (`Main_v4.0` bare ATmega328P + CH340C and `Main_v5.0` ESP32 + OLED) build directly on this validated mechanical footprint.

---

## PCB Layout, 3D View & Schematic

### 3D Assembly View
![Angled EasyEDA 3D Render of AIO Line](aio-line-pcb2-3.png)

### 2D Copper Layout (EasyEDA Pro)
![AIO Line 2D PCB Layout](assets/pcb-2d.png)

### Schematic (EasyEDA Pro)
![AIO Line Schematic](assets/schematic.png)
