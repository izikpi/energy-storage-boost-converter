# Energy Storage Boost Converter — Design and Loss Analysis

Analysis and design of a boost converter for a battery energy storage system,
covering passive component design, steady-state equivalent-circuit modelling,
PLECS simulation, and semiconductor loss assessment. Completed as a graduate
project for ECSE 4080 (Semiconductor Power Electronics) at Rensselaer
Polytechnic Institute.

## Overview

The converter steps a 500 V battery up to a 750 V DC link at a rated inductor
current of 20 A. The work spans the full design cycle:

- **Passive design** — the inductor and capacitor are sized from ripple
  specifications (inductor current ripple within 5%, capacitor voltage ripple
  within 1%), using the small-ripple approximation and volt-second / charge
  balance.
- **Steady-state modelling** — a DC transformer (equivalent-circuit) model is
  derived including MOSFET on-state resistance, giving the output voltage as a
  function of battery voltage and duty cycle.
- **Simulation** — both the switching converter and the steady-state
  equivalent circuit are built in PLECS and compared across three operating
  conditions.
- **Loss assessment** — conduction and switching losses are computed for the
  upper (synchronous) and lower (active) switches.

Two operating points are studied: 20 kHz switching with MOSFET R_DS(on) at
25 °C, and 40 kHz with R_DS(on) at 175 °C, using device data for the Infineon
SiC MOSFET IMZ120R060M1H.

## Key results

**Passive design**

| Frequency | Inductance | Capacitance |
| --------- | ---------- | ----------- |
| 20 kHz    | 8.33 mH    | 29.63 uF    |
| 40 kHz    | 4.17 mH    | 14.8 uF     |

**Steady-state duty cycle** (three operating conditions, 20 kHz case):
0.665 at rated (500 V -> 750 V), 0.498 for a 1000 V output reference, and
0.531 for a discharged-battery case (400 V -> 750 V).

**Loss assessment** (rated condition, 20 kHz, 25 °C): conduction losses of
about 16 W (upper switch) and 8 W (lower switch); switching loss of about
4.8 W for the active switch. Higher temperature and frequency (175 °C,
40 kHz) increase conduction loss substantially, as captured in the report.

The switching-converter and steady-state models agree closely on average
values; the converter model additionally shows the expected switching ripple
that the ripple-free equivalent circuit does not.

## Files

```
energy-storage-boost-converter/
├── README.md
├── .gitignore
├── energy_storage_boost_converter.plecs   # PLECS simulation model
└── boost_converter_report.pdf             # full project report
```

## Running the model

Open `energy_storage_boost_converter.plecs` in PLECS (4.8 or newer). The
operating point is selected with the `run` variable in the model
initialisation commands: `run = 1` for 500 V -> 750 V, `run = 2` for the
1000 V output case, and any other value for the 400 V -> 750 V case. The
switching frequency `fs` and device parameters are also set there.

## Tools

- PLECS for switched-circuit and steady-state simulation.
- Device loss data based on the Infineon SiC MOSFET IMZ120R060M1H. The
  manufacturer datasheet is not redistributed here; it is available from
  Infineon.

## Team

This was a group project (Team 15) for ECSE 4080 at Rensselaer Polytechnic
Institute. Israel Robert Zikpi contributed to the converter design, PLECS
modelling, and loss analysis.

> Teammates: _add your group members' names here, or remove this line if you
> prefer._

## Note

The report PDF included here is the corrected final version. Figures and full
derivations are in that report.
