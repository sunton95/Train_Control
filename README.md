# Train Control

A control system for the switches (turnouts) on a Märklin model railway. Press a button on a touch screen, and a custom circuit board by the track moves the right switch.

I wanted a project that combined hardware, firmware and software, with several devices talking to each other. When my father picked up his childhood interest in model railways again, it was a good opportunity to build one.

| Control hub | Node in its enclosure |
|:---:|:---:|
| ![Raspberry Pi with a touch screen in a blue 3D-printed case](https://i.imgur.com/FQZg7Ew.jpg) | ![Red 3D-printed enclosure with green screw terminals](https://i.imgur.com/KG89BVh.jpeg) |

## How it works

1. **Hub:** a Raspberry Pi with a touch screen shows one button and one status light per switch. The interface is written in Python with PyQt5.
2. **Communication:** each press is sent over USB to an Arduino, which passes it on over I²C.
3. **Node:** the node with the right address powers one of the two coils in the switch for about half a second, then turns everything off.

Each node controls seven switches. The address has four bits, so one bus can hold 15 nodes, or 105 switches. The interface is set up for 19 switches on three nodes.

A command to a node is one byte: the switch number times ten, plus the position (1 or 2). For example, 31 moves switch 3 to position 1.

## The node board

Designing this board was the main part of the project.

- **Controller:** an ATmega328 with 14 outputs, four address inputs and I²C.
- **Outputs:** 14 MOSFETs, two per railway switch, each with a gate resistor and a pull-down resistor.
- **Power:** 16–24 V AC from the track, depending on the power supply. It is rectified and stepped down to 5 V for the control circuit.
- **Address:** set with a four-way DIP switch.

The board went through three versions:

1. The first had a discrete buck converter.
2. The second was smaller and used a ready-made converter module (NCS1S2405SC).
3. The third added pull-down resistors on the address inputs and moved the output resistors to the back. It has two copper layers and measures about 66 × 62 mm.

<img src="https://i.imgur.com/KDHDt2H.jpeg" alt="Two blue circuit boards side by side, the smaller second version without components and the first version with components mounted" width="400">

*The second version (left) and the first (right)*

## Run the interface

The interface starts without any hardware connected:

```bash
pip install PyQt5 pyserial
cd "Python Code/ui_pyQT"
python interface.py
```

The serial port lines in `serial_com.py` are commented out. To control real nodes, uncomment them and set your own port.

## Folders

| Folder | Contents |
|---|---|
| `Electronics` | Schematics (Multisim), board layouts (Ultiboard) and Gerber files. The last version is named `1_3` |
| `Atmega Code` | Firmware for the nodes, and for the Arduino between the hub and the nodes |
| `Python Code` | Touch-screen interface |
| `3D Model` | Enclosures for the hub and the nodes (Inventor and STL) |

## Limitations

This is a hobby prototype. The board has no input fuse and no flyback diodes across the switch coils, so add both if you build on the design.

The nodes do not report back. The status lights show the last command, not the actual position of the switch.
