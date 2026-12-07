# Arquitectura de Computadoras — Procesador RISC-V (RV32I) en FPGA

Repositorio de los Trabajos Prácticos de **Arquitectura de Computadoras** (*Universidad Nacional de Córdoba*), integrando desde bloques digitales fundamentales hasta un **procesador RISC-V (RV32I) segmentado de 5 etapas** con **Debug Unit por UART**, sintetizado y validado en una FPGA **Digilent Nexys 4 (Xilinx Artix-7)** a **90 MHz**.

---

## Trabajos Prácticos

| TP | Descripción | Rama / Ubicación | Estado |
| :---: | :--- | :--- | :---: |
| **TP1** | **ALU** — Unidad Aritmético-Lógica parametrizable y testbenches en Verilog. | Rama [`tp1-dev`](https://github.com/TheRabbitt/arquitectura-de-computadoras/tree/tp1-dev) | Completado |
| **TP2** | **UART + ALU** — Controlador serie TX/RX con generador de baudios integrado a la ALU. | Rama [`tp2-dev`](https://github.com/TheRabbitt/arquitectura-de-computadoras/tree/tp2-dev) | Completado |
| **TP3** | **CPU RISC-V RV32I** — Pipeline de 5 etapas, *Forwarding/Hazards*, Memorias Dual-Port BRAM, Debug Unit UART y suite Python (ensamblador, GUI, CLI y juego RPG sobre FPGA). | [`TP3-CPU-RISCV/`](./TP3-CPU-RISCV/README.md) (`main`) | Completado |

---

## Destacado: TP3 — Procesador RISC-V RV32I en FPGA

Todo el detalle técnico, protocolo binario UART, instrucciones de síntesis/simulación y uso del software se encuentra en [**`TP3-CPU-RISCV/README.md`**](./TP3-CPU-RISCV/README.md).

- **Hardware (Verilog sintetizable):** 33 instrucciones RV32I, pipeline de 5 etapas (`IF`, `ID`, `EX`, `MEM`, `WB`), resolución de *data/load-use/control hazards* por hardware, memorias Dual-Port inferidas en BRAM (`RAMB36E1`) y control `RUN`/`STEP` por *clock-enable* sin intervenir el reloj.
- **Implementación en FPGA (Artix-7):** Cierre de timing a **90 MHz** mediante `MMCME2_BASE` + `BUFG` (**0 failing endpoints** en Vivado) y diagnóstico en tiempo real sobre los 16 LEDs de la Digilent Nexys 4.
- **Verificación:** 23 testbenches unitarios y de integración + pruebas en hardware real.
- **Software de PC (Python):** Ensamblador RV32I propio, cliente UART binario (`115200 8N1`), depurador gráfico (Tkinter), CLI interactiva y un juego RPG cuya lógica de combate corre directamente en código máquina RISC-V dentro de la FPGA.

---

## Inicio Rápido (TP3)

```bash
git clone https://github.com/TheRabbitt/arquitectura-de-computadoras.git
cd arquitectura-de-computadoras/TP3-CPU-RISCV

# Instalar dependencia serial para el software de PC
pip install -r sw/requirements.txt

# Lanzar la interfaz gráfica de depuración (reemplazar COM7 por el puerto de la FPGA)
python sw/main.py --port COM7

# O ejecutar el juego RPG interactivo sobre el procesador RISC-V en la FPGA
python sw/juego_rpg.py --port COM7
```

---

## Tecnologías Utilizadas

- **HDL:** Verilog-2001 (sintetizable para Xilinx Artix-7)
- **EDA & Simulación:** Xilinx Vivado (`xvlog`, `xelab`, `xsim`, Timing Signoff)
- **Hardware:** Digilent Nexys 4 (`xc7a100tcsg324-1`) — USB-UART FT2232HQ
- **Software:** Python 3 (`pyserial`, `tkinter`)

---

## Autores

- **Ezequiel Matías Landaeta** — `ezequiel.landaeta@unc.edu.ar`
- **David Agüero** — `david.aguero@unc.edu.ar`
- **Institución:** Universidad Nacional de Córdoba — *Arquitectura de Computadoras*

## Licencia

Este proyecto está bajo la licencia MIT — ver el archivo [LICENSE](./LICENSE) para más detalles.
