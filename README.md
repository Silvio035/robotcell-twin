# Robot Cell Digital Twin

Web digital twin of the Inatel robot cell: Stäubli + Jaka Minicobo, two
conveyors, B&R Power Panel PLC. The PLC signals are published over MQTT and
the website draws the cell live. This repository also holds the cell's
Automation Studio project (`plc/`).

Live site: [inatel-robotcell-twin.netlify.app](https://inatel-robotcell-twin.netlify.app/).

![The twin in demo mode: 3D view of the cell, cycle steps and PLC I/O](docs/images/twin-demo-3d.png)

*Demo mode: the Jaka picks the plate while the PLC is at step 1. Values are simulated, see below.*

Project overview: [docs/README.md](docs/README.md). Plan to get live data
online: [docs/publishing-plan/](docs/publishing-plan/README.md).

## What is real and what is simulated

The website has no live connection to the cell yet. **Run demo without
broker** generates every value in the browser. The table shows which values
already match the real cell and which ones are placeholders.

| Data | Source | Status today | Real when |
|---|---|---|---|
| I/O map (which signal is on which channel) | `IoMap.iom` in the PLC project + Table I of the handout | **Confirmed**, matches both | Already real |
| Handshake and sequence signals (whiteboard application) | PLC | **Simulated** in the demo, from `src/sim/timeline.json`, which follows the new `NewProgram` with made-up timing | The PLC sends its I/O ([steps 2–3](docs/publishing-plan/README.md)) |
| `Emergencia` | PLC | **Simulated**, always safe (TRUE). Polarity confirmed in the PLC code | Same as above |
| Progress pulses `Jaka_DO5`, `Staubli_DO6`, `Staubli_DO7` | Robot programs | **Simulated**; the twin also works without them (timed) | The robot programs pulse them ([whiteboard-application](docs/whiteboard-application.md#robot-programs)) |
| `Etapa`, `iContador` (step, completed cycles) | PLC variables via the bridge | **Simulated** in the demo, shown in the Cycle panel | Same as above |
| Robot axes: Stäubli TS60 4-axis SCARA (J3 in mm), Jaka MiniCobo 6-axis | Nameplates and photos | **Confirmed** | Already real |
| Robot phase ("picking the part", "drawing the square", ...) | Estimated from the PLC handshake signals | **Estimated**, exact at each PLC event, timing learned from the cycles seen | Exact for every phase once the robot programs pulse the progress outputs ([robot-estimation](docs/robot-estimation.md)) |
| Robot joint angles | Estimated from the phase + taught poses | **Placeholder poses** computed from the layout; timed by joint motion, SCARA lifts J3 before travelling and keeps the pen down while drawing | Real poses copied from the pendants into `src/model/poses.ts`. Live joints from the controllers override the estimate if ever published |
| Robot geometry (link lengths, Stäubli stroke) | Datasheets (TS60 620 mm reach, MiniCobo 580 mm reach) | **Placeholder**, link split and stroke guessed | TS60 manual / nameplate ([robot-estimation](docs/robot-estimation.md#drawing-to-scale)) |
| Cell layout (bases, conveyor, plate start and stand, whiteboard, marker holder) | `src/model/layout.ts` | **Placeholder**, chosen so both robots reach their points | Measured on the cell |
| Plate, parts and marker position, ink of the squares, cycle time | Estimated from sensors, conveyor output and gripper state | **Estimated**, exact at both sensors and at each DONE signal | Already from PLC signals once they are live |

The PLC only exchanges digital I/O with the robots. It never knows where the
arms are, but it knows what each robot is doing. The website uses that to
move the robots between taught poses: see
[docs/robot-estimation.md](docs/robot-estimation.md).

## Requirements

- Node.js 18.18+ (20 LTS recommended)

## Setup

```bash
npm install
cp .env.example .env.local   # broker URL and topic prefix (no secrets)
npm run dev
```

Open the printed URL, then enter a broker username and password, or click
**Run demo without broker**.

## Demo mode (no broker)

**Run demo without broker** plays the PLC cycle from `NewProgram` inside the
browser (`src/sim/demo.ts`): Jaka places a part, the conveyor carries it to
the Stäubli, the Stäubli picks it. No MQTT is involved. Only PLC I/O is
generated; the robot motion comes from the same estimator used with real data.

## MQTT simulator

Publishes the same cycle to a real broker, to test the full MQTT path. It
uses the native MQTT port (8883), not WebSockets:

```bash
MQTT_URL=mqtts://<cluster-id>.s1.eu.hivemq.cloud:8883 \
MQTT_USERNAME=<user> MQTT_PASSWORD=<pass> npm run simulate
```

The website shows **Source: SIMULATED** while it runs. Do not run it while
the real PLC/bridge publishes on the same prefix.

## 3D view

The cell panel has two tabs: **Top view** (2D, to scale, with the signal
lists) and **3D**. The 3D view uses simple shapes built from the robot
geometry and is loaded only when the tab is opened. Details:
[docs/3d-plan.md](docs/3d-plan.md).

## Build and deploy

```bash
npm run build      # type-check + production build into dist/
```

Deploy steps for Netlify and Firebase Hosting:
[docs/publishing-plan/04-website-deploy.md](docs/publishing-plan/04-website-deploy.md).

## Repository layout

```
plc/ProjetoFinalRobotica/   Automation Studio 4.1 project (PLC + HMI)
src/                        Website (React + TypeScript + Vite)
scripts/simulate.mjs        MQTT simulator
docs/                       Project docs, MQTT contract, publishing plan
```

The PLC project in git is missing some files on purpose (B&R Runtime
binaries, build output, per-user settings). See
[docs/plc-program.md](docs/plc-program.md#files-kept-out-of-git).
