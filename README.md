# Valentino Rao

Electronic Engineering student (4th year) at **UTN – Facultad Regional Córdoba**, Argentina.
I mostly work on embedded systems and the boards they run on: STM32 at register level with FreeRTOS,
analog front ends, and PCBs I design in KiCad and assemble myself.

<a href="mailto:valenrao10@gmail.com"><img src="https://img.shields.io/badge/Gmail-valenrao10-EA4335?style=flat-square&logo=gmail&logoColor=white"></a>
<a href="mailto:402308@electronica.frc.utn.edu.ar"><img src="https://img.shields.io/badge/UTN--FRC-402308-0B5394?style=flat-square"></a>
<a href="https://www.linkedin.com/in/valentino-rao/"><img src="https://img.shields.io/badge/LinkedIn-Valentino_Rao-0A66C2?style=flat-square&logo=linkedin&logoColor=white"></a>

## Research

**GInTEA** · Grupo de Investigación y Transferencia en Electrónica Avanzada, UTN-FRC · *2026 – present*<br>
Undergraduate research fellow. I'm commissioning a [TinyGS](https://tinygs.com) ground station that receives
telemetry from LEO satellites over LoRa, and designing its power supply and the 3D-printed mounts for a rotating
antenna base. → [`gintea-lora`](https://github.com/Valentino-Rao/gintea-lora)

**CIII** · Centro de Investigación en Informática para la Ingeniería, UTN-FRC · *2025*<br>
Undergraduate research fellow. Designed educational Arduino shields (stepper driver, 16×2 LCD) and Raspberry Pi HATs:
schematic, layout, CNC-milled PCBs, SMD/THT assembly and bench testing.

## Projects

### 3-band equalizer · [`electronica-aplicada-2/…/ecualizador`](https://github.com/Valentino-Rao/electronica-aplicada-2/tree/main/practico/tps/ecualizador)

<p>
  <img src="assets/ecualizador_render_perspectiva.png" width="49%">
  <img src="assets/ecualizador_render_arriba.png" width="49%">
</p>
<p align="center">
  <img src="assets/ecualizador_bode.png" width="60%">
</p>

Analog 3-band equalizer on ±15 V (about ±15 dB per band), with a Blue Pill that reads the envelope of each band
and draws it as bars on an OLED, with peak hold and clipping detection. The firmware runs FreeRTOS directly on
registers, no HAL: one ADC burst by DMA every 20 ms, UART telemetry by DMA, the clip comparator on an interrupt.
Double-sided board in KiCad, simulated in LTspice before building it.
Board and simulations in [`electronica-aplicada-2`](https://github.com/Valentino-Rao/electronica-aplicada-2/tree/main/practico/tps/ecualizador),
firmware in [`tecnicas-digitales-2`](https://github.com/Valentino-Rao/tecnicas-digitales-2/tree/main/practico/tps/ecualizador/firmware).
Final project for *Electrónica Aplicada II* and *Técnicas Digitales II*.

### Traffic light controller · Hackathon 2026 · [`hackaton-2026-central-semaforica`](https://github.com/Valentino-Rao/hackaton-2026-central-semaforica)

<p>
  <img src="assets/hackaton_protoboard.jpg" width="38%">
  <img src="assets/hackaton_panel.png" width="60%">
</p>

Controller for a two-phase intersection on a Blue Pill with FreeRTOS. It samples LED current, ambient light,
traffic demand and the backup battery in the background, and switches by itself between the normal 80 s cycle,
night flashing, rush hour and fault modes. A Python script on the PC reads the telemetry over UART, shows it
live and logs it to CSV. Team G11.

### Single-cycle ARM processor · [`tecnicas-digitales-2/…/tp8`](https://github.com/Valentino-Rao/tecnicas-digitales-2/tree/main/practico/tps/tp8)

<p>
  <img src="assets/tp8_datapath.png" width="49%">
  <img src="assets/tp8_simulacion.png" width="49%">
</p>

SystemVerilog single-cycle ARM extended with `CMP`, a barrel shifter, `EOR` and `LDRB`, with testbenches.

## Coursework

Everything from my 4th year (notes, assignments, lab reports, past exams), public so whoever takes
these courses next can use it. In Spanish.

| Course | Repo |
| :--- | :--- |
| Técnicas Digitales II | [`tecnicas-digitales-2`](https://github.com/Valentino-Rao/tecnicas-digitales-2) |
| Electrónica Aplicada II | [`electronica-aplicada-2`](https://github.com/Valentino-Rao/electronica-aplicada-2) |
| Medidas Electrónicas I | [`medidas-electronicas-1`](https://github.com/Valentino-Rao/medidas-electronicas-1) |
| Teoría de los Circuitos II | [`teoria-de-los-circuitos-2`](https://github.com/Valentino-Rao/teoria-de-los-circuitos-2) |
| Sistemas de Comunicaciones | [`sistemas-de-comunicaciones`](https://github.com/Valentino-Rao/sistemas-de-comunicaciones) |
| Máquinas e Instalaciones Eléctricas | [`maquinas-e-instalaciones-electricas`](https://github.com/Valentino-Rao/maquinas-e-instalaciones-electricas) |
| Seguridad, Higiene y Medio Ambiente | [`seguridad-higiene-y-medio-ambiente`](https://github.com/Valentino-Rao/seguridad-higiene-y-medio-ambiente) |

## Tools

**Languages** C · C++ · SystemVerilog · ARM assembly · Python · MATLAB/Octave<br>
**Embedded** STM32 (registers, CMSIS) · FreeRTOS · ESP32 · LoRa<br>
**Hardware** KiCad · LTspice · ngspice · CNC PCB milling · SMD/THT soldering<br>
**Other** Linux · Git · LaTeX

Spanish (native) · English (B2) · German (A1)
