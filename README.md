# Hi, I'm Aysel 👋

Electrical engineering student at **Florida Atlantic University** (dual enrollment, 115 credits) working on **hardware for efficient AI** and **energy hardware**. Hardware engineering intern at Aventusoft and founder of ThermoVolt Marine. I like problems that go unnoticed: wasted heat on ships, hearts that need monitoring, compute that burns too much power.

## 🔬 Hardware & AI hardware

**[pbit-rtl](https://github.com/aysel-elsh/pbit-rtl)**: synthesizable SystemVerilog p-bits (probabilistic bits) and a coupled p-bit network that samples a Boltzmann distribution in hardware. Demo: an invertible AND gate that runs forwards *and* backwards (98% correct inference). Self-checking testbenches, Verilator lint, Yosys synthesis, CI.

**[pbit-energy-bench](https://github.com/aysel-elsh/pbit-energy-bench)**: does p-bit sampling actually save energy? INA219-measured benchmark on a Raspberry Pi against a small neural net.

Both come out of my research at the **FAU AI Sandbox** on low-power AI hardware: a probabilistic-bit chip designed to run AI models more efficiently than GPUs/CPUs.

**Medical device hardware @ Aventusoft**: hardware lead on HEMOTAG, a miniature cardiac-monitoring wearable. End-to-end PCBs from schematic to soldering and test; led the wireless charging design. Best Technical Excellence Award.

## ⚡ Energy hardware

**[ThermoVolt Marine](https://github.com/aysel-elsh/thermovolt-marine)**: solid-state thermoelectric system that turns marine engine waste heat into electricity and cools discharge water.
- Bench results: 512 W heat removed, 7.33 °C discharge temperature drop, 7.81 V output (15 trials, p < 0.001)
- Patent pending · Zenodo preprint · abstract accepted to IOCMSE 2026 (MDPI)
- FAU Runway Accelerator · FAU WAVE funding · 2026 National Green Difference Award

**[tegkit](https://github.com/aysel-elsh/tegkit)**: dependency-free Python toolkit for modelling thermoelectric generators (power, efficiency, ZT, I-V curves, Peltier cooling, heat-sink sizing, real-module presets, CLI). Contributors welcome: see *good first issue*.

## 🧰 Engineering tools I built

**[eecalc](https://github.com/aysel-elsh/eecalc)**: the electronics math you keep Googling: IPC-2221 trace width, E-series values, dividers, LED resistors, RC/LC filters. Zero dependencies.

**[eecalc-mcp](https://github.com/aysel-elsh/eecalc-mcp)**: MCP server that gives AI assistants exact electronics math instead of guesses.

**[datasheet2json](https://github.com/aysel-elsh/datasheet2json)**: pulls spec tables (absolute max ratings, electrical characteristics, timing) out of datasheet PDFs into JSON/CSV. Offline.

**[claude-skills](https://github.com/aysel-elsh/claude-skills)**: agent skills for sizing thermoelectric generators and Peltier coolers from real datasheets.

## 🛠️ Skills

**Hardware:** `SystemVerilog` `Verilog` `VHDL` `KiCad` `PCB design` `Embedded (Arduino / Portenta)` `Raspberry Pi`
**AI / software:** `Python` `C/C++` `TensorFlow` `TensorRT` `MATLAB` `Linux` `Git`
**Verification & tools:** `Icarus Verilog` `Verilator` `Yosys` `GitHub Actions`
**Also:** `ROS` `Unity` `Next.js` `TypeScript`

## 🏆 Highlights

- 1st place, Palm Beach Regional Science & Engineering Fair
- Top Sustainability Innovation Award, Florida State Science & Engineering Fair
- 3rd place, Florida Stockholm Junior Water Prize
- Future Waves state finalist (top 10 statewide)
- National Merit Commended Scholar · Harvard CS50 certificate

## 📫 Find me

[Website](https://aysel-elshenawy.vercel.app) · [LinkedIn](https://www.linkedin.com/in/aysel-elshenawy/) · aelshenawy2023@fau.edu
