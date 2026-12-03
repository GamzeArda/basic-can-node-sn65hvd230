# Basic CAN Node PCB – SN65HVD230

This is a CAN Node PCB design using **KiCad 10** as a learning project.

<br>The main component of this project is the SN65HVD230 CAN transceiver to convert microcontroller TX and RX signals into differential CAN communication signals, allowing a microcontroller to communicate with other devices over a CAN bus.

<br>

![3D render of the Basic CAN Node PCB](images/pcb-3d.png)

<p align="center">
  <em>3D visualization of the PCB generated using KiCad's 3D Viewer.</em>
</p>

<br>

## Project overview

The main purpose of this project is to design a CAN transceiver module using the SN65HVD230.

The SN65HVD230 converts the microcontroller's TX signal into CAN bus data through CANH and CANL. It also receives data from the CAN bus and converts it back into a logic-level RX signal for the microcontroller.

The board operates with a **3.3V power supply** and provides a 4 pin interface for connecting a microcontroller.

It also includes a NUP2105L protection diode for the CAN bus, a 120 Ω termination resistor with a solder jumper, and a decoupling capacitor for the power supply.

<br>

## Design previews

### Schematic

![Complete CAN Node schematic](images/schematic.png)

<br>

The schematic consists of 4 main sections:

1. **Power supply and decoupling** <br> 3.3V power input, GND connections, and a 100 nF decoupling capacitor.

2. **CAN transceiver** <br> SN65HVD230 IC, which converts the microcontroller's TX and RX signals into CAN bus communication signals.<br>
The pins D and R are the digital communication pins connecting the microcontroller to the CAN transceiver.
<br>D = Driver Input (TXD): Receives data from the microcontroller to be transmitted onto the CAN bus.
<br>R = Receiver Output (RXD): Sends received data from the CAN bus to the microcontroller.

3. **CAN bus protection** <br> NUP2105L TVS diode connected to CANH and CANL to help protect the bus against voltage transients.

4. **CAN bus termination** <br> 120 Ω resistor and a solder jumper that allows the termination to be enabled or disabled.

<br>

### PCB layout

The PCB was designed as a two-layer board.

I arranged the components to create a logical layout, placing the microcontroller header on one side, the CAN bus terminal block on the other side, and the transceiver and protection components between them.

I also configured the SN65HVD230 transceiver for **high-speed mode** by connecting its RS pin (pin 8) directly to GND, as specified in the datasheet.

During routing, I paid attention to the CANH and CANL signals because they carry differential CAN communication. I tried to routed them close to each other, using the same track width and keeping their paths as similar as possible.

The NUP2105L protection diode was placed close to the CAN connector, with short connections to CANH, CANL, and GND. This helps provide a short path for transient currents to reach ground before they travel further into the board.

I also placed the 100 nF decoupling capacitor close to the transceiver and added GND copper zones on both PCB layers to provide a common ground connection.

![Basic CAN Node PCB layout](images/pcb-layout.png)



## Main features

- SN65HVD230 CAN transceiver operating with a 3.3V supply.
- CAN communication through CANH and CANL differential signals.
- NUP2105L TVS diode for CAN bus transient protection.
- Optional 120 Ω CAN bus termination using a solder jumper.
- 100 nF decoupling capacitor for the power supply.
- Four pin microcontroller interface.
- Three pin CAN bus terminal block.
- Two-layer PCB with GND copper zones and ground stitching vias.

<br>

## Key components

Here are the main components and their values that I used in this project:

| Component | Value / Part |
|---|---|
| CAN Transceiver (U1) | SN65HVD230 |
| TVS Protection Diode (D1) | NUP2105L |
| Decoupling Capacitor (C1) | 100 nF |
| Termination Resistor (R1) | 120 Ω |
| Solder Jumper (JP1) | 2-pad open solder jumper |
| CAN Connector (J1) | 3-pin terminal block, 3.50 mm pitch |
| MCU Connector (J2) | 1x4 Pin Header |

<br>


## CAN bus connection

The three pin terminal block provides connections for the CAN bus:

- **CANH:** CAN High differential signal.
- **CANL:** CAN Low differential signal.
- **GND:** Ground reference.

The CANH and CANL lines connect the transceiver to the CAN bus. The NUP2105L protection diode is connected to these lines to help protect the interface against voltage transients.

The board also includes an optional 120 Ω termination resistor connected between CANH and CANL.


<br>

## Design workflow

1. Carefully looked at the SN65HVD230 and NUP2105L datasheets and applied the required connections in the KiCad schematic.
2. Connected the microcontroller interface and CAN bus signals according to their functions.
3. Added the TVS protection diode and the optional 120 Ω termination circuit.
4. Added the 100 nF decoupling capacitor near the CAN transceiver.
5. Assigned footprints to the schematic components.
6. Arranged the components and defined the board outline.
7. Routed the PCB tracks and added GND copper zones and stitching vias.
8. Ran the Electrical Rules Checker (ERC).
9. Ran the Design Rules Checker (DRC).
10. Reviewed the board in KiCad's 3D Viewer.

<br>

**Note:** 

The PCB design passed the final Design Rules Checker (DRC) with **0 errors and 0 warnings**.

The 3D model that i used for the J1 terminal block is a visual substitute from the Phoenix Contact library because i could not find the exact 4UCON 3D model in the KiCad library. The PCB footprint remains the selected 4UCON footprint.

The PCB is currently a design prototype and has not been manufactured or hardware-tested.

<br>

## Repository contents

```text
basic-can-node/
├── datasheet/
│   ├── NUP2105L-D.PDF
│   └── sn65hvd230.pdf
├── hardware/
│   ├── basic-can-node.kicad_pro
│   ├── basic-can-node.kicad_sch
│   └── basic-can-node.kicad_pcb
├── images/
│   ├── pcb-3d.png
│   ├── pcb-layout.png
│   └── schematic.png
├── .gitignore
└── README.md
```

<br>

## Learning outcomes

Through this project, I gained practical experience with:

- Understanding how a CAN transceiver works.
- CANH and CANL differential communication signals.
- CAN bus termination and the purpose of 120 Ω resistors.
- Using TVS diodes for CAN bus protection.
- Reading component datasheets and selecting suitable footprints.


This project helped me improve my understanding of CAN communication and the process of turning into a PCB layout.

<br>

## License

No license.