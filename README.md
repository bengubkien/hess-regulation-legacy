# hess-regulation-legacy

> [!NOTE]
> **Archived B.Sc. Capstone (2022).** This repository preserves the original Xilinx Spartan-6 VHDL implementation and thesis report for a single bidirectional DC-DC converter.
>
> It has been superseded by the current multi-layer Hybrid Energy Storage System (HESS) platform:
> - **[`hess-regulation`](https://github.com/bengubkien/hess-regulation)** — Intel MAX 10 FPGA (Verilog) 250 kHz dual-converter controller (cascaded PI, adaptive Super-Twisting sliding-mode control, diffeomorphic decoupling, CRC-16/KLV telemetry)
> - **[`hess-ems`](https://github.com/bengubkien/hess-ems)** — STM32G474RE (C11) 1 Hz Degradation-Aware PMP supervisory EMS
> - **[`hess-gui`](https://github.com/bengubkien/hess-gui)** — Python/SSE lab bench UI, FPGA flasher & instrument orchestrator

FPGA digital controller (VHDL) and full undergraduate thesis (*Proyecto Final de Ingeniería Electrónica*, **Universidad Nacional de La Plata — Instituto LEICI**, 2022) for a bidirectional DC-DC converter in a battery/supercapacitor Hybrid Energy Storage System (HESS).

**Thesis title:** *Sistemas Híbridos de Almacenamiento No Convencionales Orientados a Aplicaciones Móviles* — [Read `Informe.pdf`](informe/Informe.pdf)

---

## Control Architecture

```text
                       ┌──────────────────┐
  Buttons (add/sub) ──►│    referencia    │───────────────────────┐
                       └────────┬─────────┘                       │
                                │ ref_u / ref_i                   ▼
                                │                       ┌──────────────────┐
  Dual 12-bit SPI  ──►┌─────────┴────────┐  v_bus       │    pi_tension    │
  Pmod ADC (sdata)    │  adc_controller  ├─────────────►│   (outer loop)   │
                      │  + scaling / LPF │              └────────┬─────────┘
                      └────────┬─────────┘                       │
                               │ i_in                            ▼ (switch_i_ref)
                               │                        ┌──────────────────┐
                               └───────────────────────►│   pi_corriente   │
                                                        │   (inner loop)   │
                                                        └────────┬─────────┘
                                                                 │ 12-bit duty
                                                                 ▼
                      ┌──────────────────┐              ┌──────────────────┐
  7-seg Display   ◄───┤display_controller│              │  pwm_controller  ├──► d, d_n
  UART TX (64-bit)◄───┤    uart_tx       │              │ 20 kHz, 12-bit   │    (DC-DC)
                      └──────────────────┘              └──────────────────┘
```

---

## Hardware & Toolchain

| Component | Details |
|---|---|
| **FPGA Target** | Xilinx Spartan-6 (`xc6slx16-2csg324`), 100 MHz system clock |
| **Toolchain** | Xilinx ISE (`control/control.xise`) |
| **Language** | VHDL (fixed-point 32-bit internal datapath) |
| **Sensing** | Dual-channel 12-bit SPI Pmod ADC (`adc_controller.vhd`) + digital current filter (`filtro_corriente.vhd`) |
| **Control Modes** | Switch-selectable inner current PI (`pi_corriente.vhd`) or cascaded voltage + current PI (`pi_tension.vhd`) |
| **Actuation** | 20 kHz, 12-bit complementary PWM (`pwm_controller.vhd`) driving a bidirectional DC-DC stage built at Instituto LEICI |
| **Bench I/O** | On-board pushbuttons + 4-digit 7-segment display for live references; 64-bit UART TX telemetry |

---

## Repository Layout

```text
.
├── control/     # Xilinx ISE project, UCF pin constraints, and VHDL RTL modules
└── informe/     # Complete LaTeX thesis source, compiled Informe.pdf, and Python plotting scripts
```

---

## Credits

- **Author:** Benjamín Gubkien
- **Advisors:** Dr. Jerónimo José Moré & Dr. Paul Puleston — Instituto LEICI, Facultad de Ingeniería, UNLP
