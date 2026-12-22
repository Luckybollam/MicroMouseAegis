# Aegis: Micromouse PCB

**The circuit board for Aegis, my robot for IEEE@UCI's 2026-27 Micromouse competition. A micromouse is a small autonomous robot that maps an unknown maze and races to the center.**

Designed in KiCad, starting from the IEEE@UCI kit-mouse template. I'm the team's only member, so I'm doing the board, the assembly and the firmware myself.

![Aegis PCB layout](bloo.png)

## Status

| Part | Status |
|---|---|
| Schematic | Done |
| PCB layout | Done: passes DRC with 0 errors or violations ([DRC.rpt](DRC.rpt)) |
| Fabrication and assembly | TODO |
| Firmware and flood-fill maze solver (C++) | In progress |
| Fabrication and assembly | Not started |

## Hardware

- **Microcontroller:** STM32F103 "Blue Pill" board, programmed over an SWD header
- **Bluetooth:** Fanstel BC832 module (nRF52832, Bluetooth LE) with a 32.768 kHz crystal; custom symbol in [`BC832.kicad_sym`](BC832.kicad_sym)
- **Wall sensing:** 4 IR emitter-receiver pairs (Osram SFH4545 IR LEDs and Vishay TEFT4300 phototransistors), with the emitters switched by MOSFETs. They're placed equidistant and symmetrical across the front of the board so left and right readings match.
- **Motor driver:** L293D dual H-bridge driving two motors through 6-pin JST-SH connectors
- **Power:** battery on an XT30 connector with a slide power switch, an LM1085 5 V regulator and an NCP161 3.3 V regulator
- **Other:** 3 status LEDs and test points for battery, 5 V, 3.3 V and ground

## My changes to the kit design

- Moved the IR sensors so they are equidistant and symmetrical
- Fixed the footprint for inductor L1
- Drew the board outline
- Ran design rule checks until the layout had 0 errors or violations


## Maze solving (in progress)

Aegis will use **flood fill**, the standard micromouse algorithm:

1. Every cell stores its distance to the center, assuming there are no walls.
2. The mouse moves to the neighboring cell with the lowest distance.
3. When its IR sensors find a new wall, it re-runs a breadth-first search (BFS) from the center to update the distances.
4. After mapping the maze, it runs the shortest path it found at full speed.

Code will go in a `firmware/` folder in this repo.

## Repository layout

| Path | Contents |
|---|---|
| `bloo.kicad_sch` | Schematic |
| `bloo.kicad_pcb` | PCB layout |
| `bloo.kicad_pro`, `bloo.kicad_prl` | KiCad project files |
| `MM_Library.pretty/`, `custom_foot.pretty/` | Footprint libraries |
| `BC832.kicad_sym` | Microcontroller module symbol |
| `DRC.rpt` | Latest design rule check report |
| `img/` | Images |

## Opening the project

Install [KiCad](https://www.kicad.org/download/) 10.5 or newer. Files saved in newer versions can't be opened by older ones. Clone the repo, then open `bloo.kicad_pro`.

```bash
git clone https://github.com/Luckybollam/MicroMouseAegis.git
```

---

Based on the [IEEE@UCI 2026-27 kit-mouse template](https://github.com/TTheaT/UCI-2026-27-Kit-Micromouse). Built by [Likhith Bollam](https://www.linkedin.com/in/likhith-bollam).
