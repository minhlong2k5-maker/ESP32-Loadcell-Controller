# ESP32-S3 Load Cell Controller — 4-Channel HX711 Board with RS485 and LCD

A multi-channel **weighing / force-measurement controller** built around an **ESP32-S3** module.
It reads four load cells through four **HX711** 24-bit ADCs, shows readings on a **3.5" LCD**,
and talks to other equipment over **RS485** (RJ45 connectors).
The project covers the hardware design, done in **Altium Designer**.

> Personal project — 2026.
> *Bộ điều khiển loadcell 4 kênh dùng ESP32-S3, HX711, RS485 và màn hình LCD 3.5".*

![PCB top view](images/pcb_top.png)

## Highlights

- **Hierarchical schematic, 4 functional sheets**: Power, MCU (ESP32-S3), Load cell (HX711 × 4), RS485 + LCD.
- **4 independent load-cell channels**. Each has its own HX711 front end and a 4-pin screw terminal (E+, E−, A+, A−).
- **RS485 interface** with two RJ45 connectors (in/out), so several boards can be daisy-chained on one bus.
- **3.5" LCD** on a 14-pin header.
- **USB-C** for programming and power; a separate screw-terminal power input.
- Custom symbols and footprints made for the LCD, the 14-pin header and the KF128 terminal block (`hardware/mynewlib/`).

## Board blocks

| Sheet | Contents |
|---|---|
| `01_Power` | Input terminal, voltage regulation, power filtering |
| `02_MCU_ESP32S3` | ESP32-S3 module, USB-C |
| `03_Loadcell_HX711` | 4 × HX711 channels, screw terminals |
| `04_RS485_LCD` | RS485 transceiver, 2 × RJ45, LCD 3.5" header |

## Repository layout

```
hardware/              Altium project: .PrjPcb, Top sheet + 4 × .SchDoc, PCB1.PcbDoc, OutJob, IntLib
hardware/mynewlib/     Custom SchLib/PcbLib (LCD 3.5", 14-pin header, KF128 3.81 mm terminal)
docs/PCB_print.pdf     PCB print (top view + layer stack report)
images/                Board preview
```

Open `hardware/loadcellcontrol.PrjPcb` in Altium Designer.
Note: one connector symbol comes from a shared `Connector.IntLib` outside this repository.
Altium's standard connector library can stand in for it.

## Tools

Altium Designer · Git

## License

[MIT](LICENSE)
