# MaRTIni — v1

**Mobility and Research Testbed Initiative**
A Java AWT-based simulation framework prototype for wireless mobile network research, developed at WINLab, Rutgers University, circa 1998–1999.

---

## Authors

| Name | Institution |
|------|-------------|
| **Daneyand Singley** | WINLab, Rutgers University |
| **Roland Wunderlich** | WINLab, Rutgers University |
| **Ramnath Ravindran** | WINLab, Rutgers University |

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Historical Context](#historical-context)
3. [Repository Structure](#repository-structure)
4. [Architecture](#architecture)
5. [Source Files — Detailed Breakdown](#source-files--detailed-breakdown)
   - [MaRTIni.java — Main Applet / Application](#martinijava--main-applet--application)
   - [SimSetup.~jav — Simulation Configuration Model](#simsetupjav--simulation-configuration-model)
   - [M.java — Interface Stub Scaffold](#mjava--interface-stub-scaffold)
   - [m — Earliest Prototype Source](#m--earliest-prototype-source)
   - [MaRTIni.~jav — Intermediate Development Snapshot](#martinijav--intermediate-development-snapshot)
   - [SimSetup.java — Stub Launcher](#simsetupjava--stub-launcher)
6. [Simulation Domains and Parameters](#simulation-domains-and-parameters)
7. [GUI Design](#gui-design)
8. [Build Environment](#build-environment)
9. [Deployment History](#deployment-history)
10. [Design Intent and Planned Features](#design-intent-and-planned-features)
11. [Known State of the Code](#known-state-of-the-code)
12. [License](#license)

---

## Project Overview

**MaRTIni** (Mobility and Research Testbed Initiative) is a simulation front-end and configuration framework for wireless mobile cellular network modelling. Version 1 represents the initial prototype phase of the project, built on top of the Java AWT toolkit and designed to run both as a standalone desktop application and as a browser-embedded Java Applet.

The project was developed as part of research activities at **WINLab** (Wireless Information Network Laboratory) at Rutgers University — a premier academic wireless research institution. The codebase served as an early-stage graphical harness intended to drive a larger mobile network simulator, with direct lineage to a prior C-language simulator called **MADRASV3** (from which many of the simulation parameter names are directly inherited).

MaRTIni v1 captures the architecture and parameter space for simulating mobility patterns, radio propagation, channel assignment, handoff management, power control, and call-level statistics in a multi-cell cellular network environment — key research topics in wireless communications during the late 1990s.

---

## Historical Context

This code was authored in **1998–1999** during a period when Java (JDK 1.1) was the emerging platform of choice for cross-platform GUI and simulation tooling in academic research. The choice of Java Applet as the deployment target reflects the era — web browsers could embed Java Applets directly, making it possible to deploy interactive simulations to a wide audience without requiring local software installation.

The development tool of record was **Borland JBuilder 2**, a popular Java IDE of the time. The project files (`.jpr`) and build infrastructure are specific to JBuilder 2. The project used **JDK 1.1.6 (Borland edition)** and bundled additional libraries including **Swing 1.0.1**, **JBCL 2.0**, and **JGL 3.1.0**.

Files were transferred to and maintained on a Unix server (`liman1.rutgers.edu`) at the `/home/dsingley/projects/java/code/MaRTIni/` path, with transfers recorded in the `WS_FTP.LOG` file — evidence of the standard Windows-to-Unix development workflow of the time using WS_FTP Pro.

---

## Repository Structure

```
MaRTIni-v1/
│
├── MaRTIni.java          # Main applet/application entry point (current working version)
├── MaRTIni.~jav          # Intermediate development snapshot — contains the buttons class
├── MaRTIni.class         # Compiled bytecode (JDK 1.1)
├── MaRTIni.jpr           # JBuilder 2 project file for the MaRTIni project
├── MaRTIni.html          # JBuilder-generated project notes HTML page
│
├── SimSetup.java         # Minimal stub launcher for the SimSetup window
├── SimSetup.~jav         # Full simulation parameter model (ported from MADRASV3 global.h)
│
├── M.java                # Interface scaffold with TODO stubs across multiple AWT interfaces
├── M.jpr                 # JBuilder 2 project file for the M sub-project
├── M.html                # JBuilder-generated project notes HTML page
│
├── m                     # Earliest prototype: self-contained applet + buttons panel
├── buttons.class         # Compiled bytecode for the buttons Panel class
│
└── WS_FTP.LOG            # FTP transfer log — deployment history to liman1.rutgers.edu
```

> **Note on `.~jav` files:** JBuilder 2 automatically created backup copies of source files with the `.~jav` extension when saving. In this project, the `.~jav` files are historically significant — they contain *earlier or alternate versions* of the code that reveal the development progression and, in the case of `SimSetup.~jav`, contain the complete simulation parameter model that was not yet migrated into the `.java` file.

---

## Architecture

The overall design of MaRTIni v1 follows a classic MVC-inspired separation for a simulation tool:

```
┌─────────────────────────────────────────────────┐
│                   MaRTIni (Applet)               │
│  ┌──────────────┐    ┌─────────────────────────┐ │
│  │  MenuBar     │    │  buttons (Panel)         │ │
│  │  - SimSetup  │    │  - Start Button          │ │
│  │  - Map       │    │  - Quit / Exit Button    │ │
│  │  - Time      │    └─────────────────────────┘ │
│  │  - Speed     │                                 │
│  │  - Statistics│    ┌─────────────────────────┐ │
│  │  - Power     │    │  SimSetup (configuration)│ │
│  │  - Propagation    │  - Map, Time, Speed      │ │
│  │  - Resource  │    │  - Statistics, Power     │ │
│  │  - Grid      │    │  - Propagation, Resource │ │
│  │  - RadioChan │    │  - Grid, RadioChannel    │ │
│  └──────────────┘    └─────────────────────────┘ │
└─────────────────────────────────────────────────┘
```

- **`MaRTIni`** acts as the top-level container — both the Java Applet lifecycle host and a standalone AWT `Frame` application.
- **`buttons`** is a reusable `Panel` subclass that holds the primary action controls (Start, Quit/Exit).
- **`SimSetup`** is the configuration model — a hierarchy of static inner classes representing each domain of the simulation parameter space.
- **`M`** is a design-time interface exploration stub used to map out all the AWT interfaces that the system would ultimately implement.

---

## Source Files — Detailed Breakdown

### `MaRTIni.java` — Main Applet / Application

**File:** [`MaRTIni.java`](MaRTIni.java)

This is the current working version of the main application class. `MaRTIni` extends `java.applet.Applet`, making it deployable both as a web applet and as a standalone Java application via the `main()` entry point.

**Key responsibilities:**
- Declares and constructs ten `MenuItem` instances for the application's primary navigation menu, mapping to each simulation sub-system: SimSetup, Map, Time, Speed, Statistics, Power, Propagation, Resource, Grid, and RadioChannel.
- Declares a `MenuBar` and a top-level `Menu` labelled "MaRTIni" to which all menu items are added.
- The `jbInit()` method (a JBuilder IDE convention) handles all GUI widget initialization and wiring.
- The `init()` method (the Applet lifecycle entry) sets a `BorderLayout` but at this snapshot does not yet instantiate sub-panels — this was an in-progress state.
- The `main()` method wraps the applet in an AWT `Frame` sized at 640×480 pixels, enabling standalone execution outside a browser.

**Declared fields:**
| Field | Type | Purpose |
|-------|------|---------|
| `menuBar1` | `MenuBar` | Top-level menu bar attached to the applet frame |
| `menu1` | `Menu` | Single top-level menu labelled "MaRTIni" |
| `menuItem1`–`menuItem10` | `MenuItem` | One item per simulation domain (SimSetup through RadioChannel) |
| `textField1` | `TextField` | Placeholder input field added to the applet body |

---

### `SimSetup.~jav` — Simulation Configuration Model

**File:** [`SimSetup.~jav`](SimSetup.~jav)

This is the most technically substantial file in the project. It defines an `abstract class SimSetup` composed entirely of **static inner classes**, each representing a distinct domain of the wireless network simulation. The comment at the top of the file explicitly records its origin:

> `/* This file contains variables from the file global.h in MADRASV3 */`

This file is a direct Java port of the global configuration header from **MADRASV3**, a C-language mobile cellular simulator. Each inner class maps to a category of simulation parameters.

#### `SimSetup.Map`
Controls the visual rendering of the simulation map.

| Parameter | Value | Description |
|-----------|-------|-------------|
| `dScale` | `0.07` | Scale factor for map rendering |
| `dObjScale` | `0.16` | Scale factor for on-map objects (terminals, base stations) |
| `BaseColors` | `true` | Whether to use color-coded base station visualization |
| `BaseLines` | `true` | Whether to draw coverage lines from base stations |

#### `SimSetup.Time`
Governs all time-domain parameters of the simulation run.

| Parameter | Type | Description |
|-----------|------|-------------|
| `dSimTime` | `double` | Total simulation run time |
| `dTransTime` | `double` | Transient warm-up period before statistics are collected |
| `dPosTmRes` | `double` | Time resolution for mobile terminal position updates |
| `dSirTmStep` | `double` | Interval between SIR (Signal-to-Interference Ratio) measurements |
| `dRsrcTmStep` | `double` | Interval between resource management events |
| `dPCTmStep` | `double` | Interval between power control algorithm iterations |
| `TimeScale` | `int` (1000) | Multiplier converting seconds to milliseconds |

#### `SimSetup.Speed`
Defines the mobility model for mobile terminals (vehicles).

| Parameter | Value | Description |
|-----------|-------|-------------|
| `dMinSpeed` | `25` | Minimum terminal speed (km/hr) |
| `dMaxSpeed` | `90` | Maximum terminal speed (km/hr) |
| `dMeanSpeed` | `25` | Mean speed used in the mobility distribution (km/hr) |
| `dSigmaSpeed` | `4.17` | Standard deviation of the speed distribution |
| `dProbAhead` | `0.6` | Probability that a mobile continues straight ahead at an intersection |

#### `SimSetup.Statistics`
Tracks call-level events and handoff outcomes throughout the simulation.

| Counter | Description |
|---------|-------------|
| `iTermIndex` | Running index of simulated terminals |
| `iNoBlocked` | Number of new call attempts blocked due to insufficient resources |
| `iNoArvl` | Total call arrivals |
| `iNoDropped` | Number of calls force-terminated (dropped) during the connection |
| `iNoFinished` | Number of calls that completed normally |
| `iNoInterAtmpt` | Number of inter-cell handoff attempts |
| `iNoSucInterHo` | Successful inter-cell handoffs |
| `iNoFailInterHo` | Failed inter-cell handoffs |
| `iNoIntraAtmpt` | Number of intra-cell handoff attempts |
| `iNoSucIntraHo` | Successful intra-cell handoffs |
| `iNoFailIntraHo` | Failed intra-cell handoffs |

#### `SimSetup.Power`
Defines the power budget boundaries for the simulation.

| Parameter | Description |
|-----------|-------------|
| `dNoisePwr` | Background thermal noise power level |
| `dMaxPwr` | Maximum allowable transmit power per terminal |

#### `SimSetup.Propogation` *(note: misspelling of "Propagation" preserved from source)*
Encodes the radio propagation model parameters, including support for Manhattan grid propagation geometry.

| Parameter | Description |
|-----------|-------------|
| `dPropCoeff` | Path loss propagation exponent |
| `MANHATTAN` | Switch/coefficient for Manhattan grid propagation model |
| `Px`, `Py`, `Xb`, `Yb`, `Y0`–`Y2`, `N1`, `N2`, `Ny` | Geometric parameters for the piecewise Manhattan propagation model |
| `dLgNrmlSigma` | Standard deviation of log-normal shadow fading |
| `dCorrDist` | Spatial correlation distance for shadow fading |

#### `SimSetup.Resource`
Governs radio resource management, call admission control, and handoff decision thresholds.

| Parameter | Value | Description |
|-----------|-------|-------------|
| `dErlang` | `0.40` | Traffic load in Erlangs per cell per channel |
| `dArrRate` | `40` | Poisson arrival rate of new call attempts |
| `dCallDur` | `1,200,000` | Mean call duration in simulation time units |
| `dSirTarget` / `dSirTargetDB` | — | Target SIR for Distributed Power Control (DPC) |
| `dSirDrop` / `dSirDropDB` | — | SIR threshold below which a call is dropped |
| `dSirNew` / `dSirNewDB` | — | Minimum SIR to admit a new call |
| `dSirHo` / `dSirHoDB` | — | SIR threshold triggering a handoff |
| `dHysSir` / `dHysSirDB` | — | SIR hysteresis band to prevent ping-pong handoffs |
| `dHysStr` / `dHysStrDB` | — | Signal strength hysteresis band |
| `dOutLimit` | — | Maximum time SIR may remain below drop threshold before call termination |
| `dHoDelay` | — | Handoff processing delay |

#### `SimSetup.Grid`
Specifies the topology of the simulated urban cell grid.

| Parameter | Value | Description |
|-----------|-------|-------------|
| `iDimension` | `2` | 2D simulation space |
| `iNoBlock` | `12` | Number of city blocks along each axis |
| `iDistRes` | `50` | Distance resolution in meters |
| `iBlockSize` | `400` | Length of one city block in meters |
| `dTtlLength` | `4800` | Total grid length (12 × 400 m) |
| `iMaxCoord` | `4750` | Maximum coordinate value |
| `iPointPBlck` | `8` | Sampling points per block |
| `iTtlPoints` | `96` | Total sampling points per axis |
| `iNumPoints` | `2160` | Total grid points in the simulation space |
| `EAST/SOUTH/WEST/NORTH` | `0/1/2/3` | Cardinal direction constants for mobility model |

#### `SimSetup.RadioChannel`
Describes the cellular radio infrastructure.

| Parameter | Value | Description |
|-----------|-------|-------------|
| `sBaseFile` | `String[]` | Input data files for base station positions |
| `dBaseHt` | — | Height of base station antennas |
| `iNoBase` | `12` | Number of base stations in the simulation |
| `iNoChannel` | `30` | Total number of radio channels in the system |
| `iNoNghbr` | — | Maximum number of co-channel interference neighbors tracked |

---

### `M.java` — Interface Stub Scaffold

**File:** [`M.java`](M.java)

`M.java` is an exploratory design artifact. It defines a class `M` that declares itself as implementing **seven Java AWT interfaces simultaneously**:

- `java.awt.Adjustable`
- `java.awt.ItemSelectable`
- `java.awt.LayoutManager`
- `java.awt.LayoutManager2`
- `java.awt.MenuContainer`
- `java.awt.PrintGraphics`
- `java.awt.Shape`

Every method body carries only a `//TODO: implement this ...` comment. This file was generated by JBuilder 2's interface implementation wizard, which would scaffold out all required method signatures for a class that implements multiple interfaces — useful for understanding what methods needed to be written for a fully realized custom AWT component.

This file represents the **design exploration phase** for a custom graphical component that would have served as the map or simulation canvas — something needing to be scrollable (`Adjustable`), selectable (`ItemSelectable`), self-laying-out (`LayoutManager/2`), part of the menu system (`MenuContainer`), printable (`PrintGraphics`), and geometrically bounded (`Shape`).

---

### `m` — Earliest Prototype Source

**File:** [`m`](m)

The file `m` (no extension) is the earliest complete prototype of the application. It is a self-contained Java source file containing two classes:

1. **`MaRTIni extends Applet`** — a stripped-down applet with only `init()` and `main()`, which adds a `buttons` panel and uses a `BorderLayout`.
2. **`buttons extends Panel implements ActionListener`** — a control panel containing two `Button` widgets ("Start" and "Quit"), each colour-coded in cyan (`new Color(0, 255, 255)`), using a bold 14pt Times font.

The `actionPerformed` handler changes the panel background colour as a visual proof-of-concept:
- Clicking **Start** → background turns **red**
- Clicking **Quit** → background turns **blue**

This file also contains a commented-out `MaRTIni()` constructor prototype that shows an earlier File/Edit menu bar design being explored before it was replaced by the simulation-domain-oriented menu structure.

---

### `MaRTIni.~jav` — Intermediate Development Snapshot

**File:** [`MaRTIni.~jav`](MaRTIni.~jav)

This JBuilder backup file is the most complete single-file snapshot of the application. It extends `MaRTIni.java` with a key addition in the `init()` method:

```java
buttons b = new buttons();
add(b);
//instantiat classes here and add them.
```

It also incorporates the `buttons` inner class (which became the `buttons.class` compiled artifact), now with the "Exit" label on the quit button (renamed from "Quit" in the `m` prototype). The comment `//instantiat classes here and add them.` is the clearest statement of the team's architectural intent: each simulation domain panel (Map, Time, SimSetup, etc.) was to be instantiated and added to the applet as sub-components, driven by the menu navigation.

---

### `SimSetup.java` — Stub Launcher

**File:** [`SimSetup.java`](SimSetup.java)

This is a minimal stub for the `SimSetup` window component. It creates a 640×480 `Frame` labelled "SimSetup" and calls `init()` which sets a `BorderLayout`. The file contains a bug — `simSetup` (lowercase) is referenced in `main()` where `s` is the declared variable name — indicating this was a work-in-progress scaffold that was never compiled or run independently.

---

## Simulation Domains and Parameters

The following table maps each menu item in the MaRTIni GUI to its corresponding simulation domain and data class:

| Menu Item | Simulation Domain | Data Class |
|-----------|------------------|------------|
| SimSetup | Master configuration launcher | `SimSetup` (top level) |
| Map | Visual/geographic rendering | `SimSetup.Map` |
| Time | Simulation time management | `SimSetup.Time` |
| Speed | Mobile terminal velocity model | `SimSetup.Speed` |
| Statistics | Call/handoff event counters | `SimSetup.Statistics` |
| Power | Transmit power budgeting | `SimSetup.Power` |
| Propagation | Radio path loss & fading model | `SimSetup.Propogation` |
| Resource | CAC / RRM thresholds | `SimSetup.Resource` |
| Grid | Urban topology definition | `SimSetup.Grid` |
| RadioChannel | Infrastructure configuration | `SimSetup.RadioChannel` |

---

## GUI Design

The MaRTIni v1 GUI is a classic AWT application window with the following layout:

- **Window size:** 640 × 480 pixels
- **Layout manager:** `BorderLayout` at the applet level
- **Menu bar:** Single "MaRTIni" menu with ten items covering all simulation sub-systems
- **Control panel:** An AWT `Panel` sub-class (`buttons`) containing two action buttons:
  - **Start** — Cyan background (`0, 255, 255`), Times Bold 14pt font
  - **Exit/Quit** — Cyan background, same font
- **TextField:** A placeholder text field was included in the JBuilder-managed version for future input binding

The visual design is minimal and functional, consistent with AWT-era Java UIs. The color choices (cyan buttons, color-feedback on click) reflect the hands-on prototype spirit of the codebase.

---

## Build Environment

| Component | Details |
|-----------|---------|
| **IDE** | Borland JBuilder 2 |
| **JDK** | JDK 1.1.6 (Borland edition) |
| **Libraries** | Swing 1.0.1, JBCL 2.0, JGL 3.1.0 |
| **Output path** | `\PROGRAM FILES\JBUILDER2\myclasses` |
| **Source path** | `\PROGRAM FILES\JBUILDER2\myprojects` |
| **Copyright** | Copyright (c) 1998 |
| **Debug info** | Enabled (`DebugInfo=1`) |
| **Compile on run** | Enabled (`CompileOnRun=1`) |

The project is split into two JBuilder project files:
- **`MaRTIni.jpr`** — Primary project containing `MaRTIni.java` and `SimSetup.java`
- **`M.jpr`** — Secondary sub-project containing `M.java` for interface exploration

---

## Deployment History

The `WS_FTP.LOG` file records two batches of file transfers from a Windows development machine to `liman1.rutgers.edu` (a Rutgers University Unix server), confirming the deployment timeline:

| Date | Event |
|------|-------|
| 1999-08-13 | Initial deployment of `MaRTIni.class`, `MaRTIni.java`, `MaRTIni.jpr`, `SimSetup.java`, `MaRTIni.html`, `buttons.class`, and `m` to `/home/dsingley/projects/java/code/MaRTIni/` |
| 1999-08-18 | Second deployment of the full project including `M.java`, `M.jpr`, `M.html` to a subdirectory `/home/dsingley/projects/java/code/MaRTIni/MaRTIni/` |
| 1999-09-18 | FTP log file itself retrieved from the server (reverse transfer) |
| 1999-09-25 | Final log retrieval recorded |

All transfers were binary mode (`B`), appropriate for Java `.class` bytecode files.

---

## Design Intent and Planned Features

Based on analysis of the code, comments, menu structure, and the `SimSetup.~jav` parameter model, the intended full feature set of MaRTIni v1 was:

1. **Simulation configuration GUI** — A panel-based configuration screen for every simulation domain (time, speed, grid, etc.) accessible from the menu bar.
2. **Map visualization** — A graphical canvas (the `M` component with `Shape` and `LayoutManager` capabilities) rendering the urban grid with base stations, mobile terminals, and coverage cells.
3. **Simulation engine integration** — The `Start` button was intended to trigger the simulation engine, with the full `SimSetup` parameter object passed as configuration. The comment `//instantiat classes here and add them` confirms the dynamic panel loading approach.
4. **Statistics display** — A live or post-run statistics view tied to the `SimSetup.Statistics` counter model.
5. **Print support** — The `PrintGraphics` interface in `M.java` shows intent for map/results printing capability.
6. **Scrollable/selectable map** — The `Adjustable` and `ItemSelectable` interfaces in `M.java` indicate a planned interactive map panel where users could scroll the view and select objects.
7. **Radio channel management view** — A dedicated panel for configuring and viewing the channel assignment across the base station grid.

---

## Known State of the Code

MaRTIni v1 is an **early-stage prototype**. The following caveats apply:

- **`M.java`** does not compile — all method bodies are empty stubs returning nothing from non-void methods (no `return` statements). This file is a design artifact, not a runnable class.
- **`SimSetup.java`** contains a reference bug (`simSetup` vs. `s`) that would prevent it from compiling as-is.
- **`SimSetup.~jav`** contains the complete parameter model but is not wired into the GUI — the full implementation was planned for a subsequent version.
- The `buttons` class action handlers change panel background color as placeholder logic — no simulation logic is connected.
- The menu items are constructed and labelled but have no `ActionListener` attached — clicking them has no effect in the v1 build.
- The `MenuBar` is constructed in `jbInit()` but is never attached to the `Frame` in `main()`, meaning it would not be visible when running as a standalone application.

These are all consistent with an active work-in-progress prototype at the point it was snapshotted.

---

## License

Copyright (c) 1998 WINLab, Rutgers University.
All rights reserved.

This software was developed for academic research purposes at WINLab, Rutgers University. Redistribution and use in source and binary forms are subject to the terms agreed upon by the authors and WINLab.
