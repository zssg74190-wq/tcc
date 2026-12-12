# NeuralZeal

**A HolyC-based experimental neural rendering and hardware-integration project for ZealOS.**

NeuralZeal is developed as an overlay for the ZealOS environment rather than as a standalone operating system or a fork of the ZealOS kernel. Its current source tree combines a software rendering pipeline, a persona-driven scene layer, PFDR fault-handling logic, and an experimental Intel Arc (DG2) driver stack.

> **Project status:** experimental / bring-up. The repository contains implementation code, tests, and hardware bring-up scaffolding. This README does not imply that every subsystem is production-ready or that the Intel Arc driver has been validated on physical hardware.

## Architecture

The high-level data flow is:

```mermaid
flowchart TD
    P["Persona / Narrative<br/>behavior and appraisal"] -->|"RenderImpulse"| R["Raster<br/>G-buffer generation"]
    R --> M["NeuralMat<br/>material inference"]
    M --> T["Temporal<br/>reprojection and reconstruction"]
    T --> O["Present<br/>VBE framebuffer"]
    T -. "GPU acceleration path" .-> X["Intel Arc Xe driver<br/>PCI / MMIO / DMA / IRQ / GuC / Display"]
    X --> T
    F["PFDR<br/>guards, retries, audit and fallback"] -. "protects risky operations" .-> R
    F -.-> M
    F -.-> T
    F -.-> X
    X -. "failure / unavailable hardware" .-> C["CPU fallback"]
    C --> O
```

### Main subsystems

| Subsystem | Responsibility |
|---|---|
| **Persona / Narrative** | Produces deterministic behavioral state and render impulses. |
| **Raster** | Builds the scene's geometry and G-buffer data. |
| **NeuralMat** | Evaluates compact neural material representations. |
| **Temporal** | Reprojects and blends frame history for reconstruction. |
| **PFDR** | Guards selected operations with retry budgets, circuit-breaker states, audit records, and fallback paths. |
| **Intel Arc driver** | Experimental DG2 bring-up: PCI discovery, MMIO, DMA, interrupts, GuC, ring submission, and display support. |
| **Boot components** | Legacy BIOS assembly stages and supporting image-generation script. |

## Repository layout

```text
repo/NeuralZeal/
├── boot/
│   ├── stage1.asm
│   ├── stage2.asm
│   ├── testboot.asm
│   └── make_usb.sh
├── docs/
│   ├── ARCHITECTURE.md
│   ├── BUILD-REAL.md
│   └── XE-BRINGUP.md
├── patches/
│   └── README.md
└── src/
    ├── Compat.HH
    ├── NeuralStart.HC
    ├── Kernel/
    │   ├── PFDR.HC
    │   ├── PFDR.HH
    │   └── PFDRTest.HC
    ├── Neural/
    │   ├── Raster.HC
    │   ├── NeuralMat.HC
    │   ├── NMTrain.HC
    │   ├── Temporal.HC
    │   ├── Pipeline.HC
    │   └── NeuralTest.HC
    ├── Persona/
    │   ├── Persona.HC
    │   ├── Persona.HH
    │   ├── Narrative.HC
    │   └── PersonaTest.HC
    └── Driver/
        ├── XePCI.HC
        ├── XeMMIO.HC
        ├── XeDMA.HC
        ├── XeRing.HC
        ├── XeIRQ.HC
        ├── XeGuC.HC
        ├── XeDisplay.HC
        ├── Xe.HC
        └── XeTest.HC
```

## Runtime integration

NeuralZeal is intended to be loaded inside a working ZealOS environment.

1. Copy the contents of `repo/NeuralZeal/src/` into a directory on the ZealOS filesystem, for example `C:/NeuralZeal/`.
2. From the ZealOS command line, load the project entry point:

   ```holyc
   Cd("C:/NeuralZeal");
   Load("NeuralStart.HC");
   ```

3. The entry point loads compatibility helpers, PFDR, rendering modules, Persona, and then the Xe driver modules in dependency order.

The entry point currently invokes `NeuralRunAll()`, which runs the available self-tests, initializes the subsystems, performs a training pass, and runs a deterministic demo. Review the test output and hardware-specific notes before treating a run as successful.

For a fuller integration or image-building workflow, see:

- [Real-machine / legacy BIOS build notes](repo/NeuralZeal/docs/BUILD-REAL.md)
- [Intel Arc bring-up checklist](repo/NeuralZeal/docs/XE-BRINGUP.md)
- [Detailed architecture notes](repo/NeuralZeal/docs/ARCHITECTURE.md)
- [ZealOS overlay and integration notes](repo/NeuralZeal/patches/README.md)

## Hardware and implementation notes

- **Target environment:** ZealOS on x86-64.
- **Primary implementation languages:** HolyC and x86 assembly.
- **GPU target:** Intel Arc / DG2. The driver is experimental; several register definitions, GuC details, and display-engine operations are explicitly marked provisional in the bring-up documentation.
- **Fallback strategy:** the design aims to retain a CPU/VBE presentation path when GPU acceleration is unavailable or a guarded operation fails.
- **Boot mode:** the documented real-machine path targets legacy BIOS. Consult the build notes for firmware settings and media limitations.

## Development principles

- Keep the ZealOS integration as an overlay where possible.
- Load HolyC modules in dependency order; `NeuralStart.HC` is the project entry point.
- Validate hardware initialization one stage at a time.
- Treat provisional GPU register definitions and firmware interfaces as unverified until checked against authoritative Intel documentation and tested on hardware.
- Prefer a controlled fallback and an audit record over taking down the host environment.

## Disclaimer

NeuralZeal is experimental systems software. Hardware initialization, DMA, interrupt handling, and boot code can crash or corrupt a machine if used incorrectly. Test on non-critical hardware and keep backups. No production stability, complete GPU support, or successful bare-metal operation is claimed by this repository.
