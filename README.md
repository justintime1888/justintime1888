<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/justintime1888/justintime1888/main/assets/header-dark.svg?v=3">
  <img src="https://raw.githubusercontent.com/justintime1888/justintime1888/main/assets/header-light.svg?v=3" alt="Justin Parra · Semiconductors, chip design and robotics · Rutgers ECE" width="100%">
</picture>

I want to make chips, and I mean actually manufacture them. Right now I'm working on yield and process control models, and my capstone is an FPGA controller that uses on-chip ML to decide when it's safe to overclock. I've also built real hardware end to end: I'm the president of **Rutgers Micromouse**, and our robot **Antigravitieee** took **1st place at the 2026 IEEE Montclair Micromouse Competition**. B.S. Electrical & Computer Engineering, Rutgers–New Brunswick, December 2027.

Open to **2027 internships and co-ops** in **semiconductor manufacturing, process and yield engineering, and chip design**. I'm willing to relocate.

[![Website](https://img.shields.io/badge/justinparra.vercel.app-000000?style=flat-square&logo=vercel&logoColor=white)](https://justinparra.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-000000?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/justin-parra-/)
[![Email](https://img.shields.io/badge/jstnp18@gmail.com-000000?style=flat-square&logo=gmail&logoColor=white)](mailto:jstnp18@gmail.com)
[![Résumé](https://img.shields.io/badge/Résumé-000000?style=flat-square&logo=readthedocs&logoColor=white)](https://justinparra.vercel.app/JustinMParra-1.pdf)

## Path

I finish one node before I start the next. Solid nodes are done, the bold ones are what I'm working on now, and dashed ones come next.

```mermaid
flowchart LR
  root([Rutgers ECE · Dec 2027]):::now

  root --> S1
  subgraph semis [Semiconductor manufacturing]
    direction LR
    S1[Wafer yield simulator]:::done --> S2[SPC fab monitor]:::now --> S3[Wafer-map defect classifier]:::locked --> S4[Run-to-run control + virtual metrology]:::locked --> S5[Fab internship]:::locked --> S6[Master's in semiconductor manufacturing]:::locked
  end

  root --> C1
  subgraph chips [Chip design]
    direction LR
    C1[FPGA capstone: per-chip ML controller]:::now --> C2[RISC-V core in Verilog]:::locked --> C3[Verification with cocotb]:::locked --> C4[Tiny Tapeout chip]:::locked
  end

  root --> R1
  subgraph robots [Robotics]
    direction LR
    R1[Antigravitieee · 1st place Montclair 2026]:::done --> R2[V2 board bring-up]:::now --> R3[Next competition]:::locked
  end

  classDef done fill:#1f6feb,stroke:#1f6feb,color:#ffffff
  classDef now fill:#ffffff,stroke:#1f6feb,stroke-width:3px,color:#111111
  classDef locked fill:#f6f8fa,stroke:#8c959f,stroke-dasharray:5 4,color:#57606a
```

**Semiconductor manufacturing:** [wafer-yield-simulator](https://github.com/justintime1888/wafer-yield-simulator) ✓ → [spc-fab-monitor](https://github.com/justintime1888/spc-fab-monitor) (now) → wafer-map defect classifier → run-to-run control → fab internship → master's
**Chip design:** FPGA capstone (now, demo Dec 2026) → RISC-V core → cocotb verification → Tiny Tapeout
**Robotics:** [Antigravitieee](https://github.com/RutgersMicromouse/Micromouse-2027) ✓ → V2 board (now) → next competition

**Timeline:** Spring 2027 (Electronic Devices, FPGA capstone, Embedded Systems I) → Summer 2027 internship → Fall 2027 (Embedded Systems II) → graduate Dec 2027 → master's

## Work

| | |
|---|---|
| **[Wafer yield simulator](https://github.com/justintime1888/wafer-yield-simulator)**<br>Poisson and negative-binomial defect models for die yield and cost per good die. Python, NumPy. | **[SPC fab monitor](https://github.com/justintime1888/spc-fab-monitor)**<br>Statistical process control for fab metrology: X-bar/R, EWMA, Western Electric rules and Cpk. Python, NumPy. |
| **Per-chip ML controller (capstone)**<br>FPGA market-data pipeline with on-chip ML that decides when to overclock, watching temperature and power. Zybo Z7, Verilog. Team project, I'm the PM and own the safety and verification work. | **[Antigravitieee](https://github.com/RutgersMicromouse/Micromouse-2027)**<br>Autonomous maze-solving micromouse. ESP32-S3, FreeRTOS, flood fill and Dijkstra, 500 Hz motion loop. 1st place, IEEE Montclair 2026. |
| **[Weave](https://github.com/justintime1888/weave)**<br>Contributor: compiles SPICE netlists into laid-out LTspice schematics. TypeScript, ElkJS. | **[justinparra.vercel.app](https://justinparra.vercel.app)**<br>Portfolio with a 3D robot you can take apart and read the firmware for, part by part. Three.js, Vercel. |

## Toolbox

**Semis** yield models, SPC and control charts, Cp/Cpk · **Chips** Verilog, FPGA (Zybo Z7, Vivado) · **Firmware** C, C++, FreeRTOS, ESP32-S3, STM32, PlatformIO · **Boards** KiCad, Altium, EasyEDA, LTspice · **Control** PID and cascade PID, flood fill, A\*, Dijkstra · **Software** Python, NumPy, TypeScript, MATLAB · **Bench** oscilloscopes, logic analyzers, SMD rework

## Activity

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/justintime1888/justintime1888/output/github-contribution-grid-snake-dark.svg">
  <img src="https://raw.githubusercontent.com/justintime1888/justintime1888/output/github-contribution-grid-snake.svg" alt="Contribution grid with a snake eating the commits" width="100%">
</picture>
