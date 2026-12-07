# Procesador RISC-V (RV32I) Pipeline de 5 Etapas + Debug Unit UART

Implementación completa en **Verilog sintetizable** de un procesador **RISC-V de 32 bits (RV32I)** segmentado en 5 etapas con resolución de riesgos por hardware, **Unidad de Depuración y Programación dinámica por UART**, cierre de timing a **90 MHz** en FPGA **Digilent Nexys 4 (Xilinx Artix-7 `xc7a100tcsg324-1`)** y una **suite de software en Python** (ensamblador, depurador GUI/CLI y un juego RPG ejecutado físicamente en el procesador sobre la FPGA).

---

## Características Principales

| Área | Detalle |
| :--- | :--- |
| **Arquitectura** | Pipeline clásico de 5 etapas (`IF` → `ID` → `EX` → `MEM` → `WB`) con latches intermedios y bits de validez por etapa. |
| **ISA Soportado** | **33 instrucciones RV32I**: aritmético-lógicas (R/I), shifts, comparaciones con/sin signo, cargas/almacenamientos de byte/half/word (`LB/LH/LW/LBU/LHU`, `SB/SH/SW`), saltos condicionales e incondicionales (`BEQ/BNE/BLT/BGE/BLTU/BGEU`, `JAL`, `JALR`), inmediatos superiores (`LUI`, `AUIPC`) y parada limpia (`EBREAK`). |
| **Resolución de Riesgos** | *Forwarding Unit* en `EX` (`EX/MEM` y `MEM/WB`), *ID Forwarding Unit* para resolución temprana de saltos en `ID`, *Write-Through* interno en el banco de registros, *Hazard Detection Unit* (*stall* de 1 ciclo en *load-use*) y *flush* selectivo de `IF/ID`. |
| **Memorias (BRAM)** | **IMEM (4 KB)** y **DMEM (1 KB)** diseñadas con arquitectura **Dual-Port** inferida en Block RAM (`RAMB36E1`) de Artix-7: reprogramación dinámica de instrucciones y lectura de datos por UART sin degradar el datapath. |
| **Debug Unit & Clock** | Control de ejecución continuo (`RUN`) y paso a paso (`STEP`) **sin intervenir el clock** (`o_core_en = (r_running & ~i_exec_done) | r_step_pulse`), con drenaje seguro del pipeline tras `EBREAK` y sincronizador `2-FF` en `uart_rx`. |
| **Frecuencia & Timing** | **`90.0 MHz`** sintetizados con `MMCME2_BASE` (`M=9`, `D=10`, VCO = 900 MHz) + `BUFG` global. **Timing Met (`0` failing endpoints)** en Vivado (camino crítico `IF/ID → ID → PC` con $F_{\max} \approx 96.56\text{ MHz}$). |
| **Interfaz UART** | `115200 bps`, 8N1, protocolo binario Little-Endian (`DVSR = 49`, error de baudios `0.35%`). |

---

## Estructura del Proyecto

```text
TP3-CPU-RISCV/
├── rtl/
│   ├── fpga_top.v                  # Top-level sintetizable (MMCM 90 MHz, BUFG, core + Debug Unit + LEDs)
│   ├── common/                     # mux2, mux3, sumador
│   ├── core/
│   │   ├── riscv_core.v            # Integración completa del pipeline de 5 etapas
│   │   ├── if_id.v, id_ex.v,       # Latches intermedios del pipeline (con enable, flush y valid)
│   │   │   ex_mem.v, mem_wb.v
│   │   ├── IF/                     # stage_if, program_counter, instruction_memory (Dual-Port BRAM)
│   │   ├── ID/                     # stage_id, register_file, control_unit, imm_gen, comparator,
│   │   │                           # hazard_detection_unit, id_forwarding_unit
│   │   ├── EX/                     # stage_ex, alu, alu_control, forwarding_unit
│   │   ├── MEM/                    # stage_mem, data_memory (Dual-Port BRAM con byte-write enables)
│   │   └── WB/                     # stage_wb
│   └── debug_unit/
│       ├── debug_unit.v            # FSM del protocolo binario UART y control del core
│       └── uart/                   # uart_top, baud_rate_generator, uart_rx (2-FF sync), uart_tx
├── tb/                             # 23 testbenches unitarios, de integración y end-to-end UART
│   ├── common/, IF/, ID/, EX/, MEM/
│   ├── debug_unit/debug_unit_tb.v  # Verificación completa PC <-> UART <-> Debug Unit <-> Core
│   └── integration/                # Tests progresivos por etapas y final_integration_tb.v
├── constraints/
│   └── fpga_top_nexys4.xdc         # Pines y constraints de reloj para Digilent Nexys 4 (Rev B)
└── sw/                             # Suite de software en Python (PC <-> FPGA)
    ├── assembler.py                # Ensamblador RV32I (etiquetas, pseudoinstrucciones, .hex/.bin)
    ├── protocol.py                 # Cliente UART binario (chunking con pacing y resync)
    ├── gui.py                      # Depurador gráfico de escritorio (Tkinter)
    ├── cli.py                      # Consola interactiva de línea de comandos
    ├── main.py                     # Punto de entrada unificado (--gui / --cli / --asm)
    ├── juego_rpg.py                # Juego "Duelo en la Mazmorra" ejecutado en la FPGA RISC-V
    ├── requirements.txt            # Dependencias Python (pyserial)
    └── programas/                  # 6 programas .asm de demostración (100% cobertura ISA + RPG)
```

---

## Protocolo Binario UART (PC ↔ FPGA)

Comunicación serie **115200 bps, 8N1**, palabras de 16 y 32 bits en **Little-Endian**. Respuestas de control: `0xA5` (`ACK`), `0x5A` (`NAK`), `0xF1` (`HALTED`).

| Código | Comando | Descripción |
| :---: | :--- | :--- |
| `0x01` | `RESET` | Detiene el core, resetea PC/registros/latches y limpia toda la DMEM → `ACK`. |
| `0x02` | `LOAD_PROG` | Recibe `2B N` + `N × 4B` instrucciones, carga IMEM vía Puerto B y limpia el estado → `ACK`. |
| `0x10` | `RUN` | Inicia ejecución continua (`r_running = 1`) → `ACK` inmediato y `HALTED` (`0xF1`) al vaciar pipeline tras `EBREAK`. |
| `0x11` | `STEP` | Ejecuta exactamente **1 ciclo de reloj** mediante `r_step_pulse` → `ACK` (o `HALTED` si finalizó). |
| `0x20` | `DUMP_REGS` | Devuelve los 32 registros `x0..x31` (128 bytes). |
| `0x21` | `DUMP_LATCHES` | Devuelve el estado empaquetado de `IF/ID`, `ID/EX`, `EX/MEM` y `MEM/WB` (72 bytes). |
| `0x22` | `DUMP_DMEM` | Recibe `2B offset` + `2B cantidad` y devuelve las palabras solicitadas de DMEM. |
| `0x23` | `DUMP_PC` | Devuelve el `PC` actual (4 bytes). |
| `0x24` | `STATUS` | Devuelve 1 byte de estado: `{4'b0, prog_loaded, draining, halted, running}`. |
| `0x25` | `DUMP_DMEM_USED` | Devuelve únicamente las direcciones escritas de DMEM según la máscara de uso (`2B K` + `K × (2B addr + 4B data)`). |

---

## Mapeo de LEDs en Nexys 4 (`o_led[15:0]`)

| LEDs | Señal / Significado |
| :--- | :--- |
| `o_led[7:0]` | Índice de palabra del `PC` actual (`debug_pc[9:2]`) |
| `o_led[11:8]` | Bits de validez de los 4 latches (`MEM/WB`, `EX/MEM`, `ID/EX`, `IF/ID`) |
| `o_led[12]` | Programa cargado por UART (`prog_loaded`) |
| `o_led[13]` | Ejecución continua activa (`running`) |
| `o_led[14]` | Drenando pipeline tras `EBREAK` (`draining`) |
| `o_led[15]` | Programa finalizado (`exec_done`: `HALTED` + pipeline vacío) |

---

## Puesta en Marcha

### 1. Síntesis e Implementación en Vivado (FPGA Nexys 4)
1. Crear un proyecto RTL en **Xilinx Vivado** seleccionando la placa/chip **`xc7a100tcsg324-1`** (Digilent Nexys 4).
2. Agregar todas las fuentes de `rtl/` y establecer **`fpga_top`** (`rtl/fpga_top.v`) como *Top Module*.
3. Agregar el archivo de restricciones **`constraints/fpga_top_nexys4.xdc`**.
4. Ejecutar **Run Synthesis → Run Implementation → Generate Bitstream** y programar la FPGA.

### 2. Simulación (Testbench End-to-End en Vivado `xsim`)
Desde la carpeta `TP3-CPU-RISCV/` (con las herramientas de Vivado en el `PATH`):

```powershell
xvlog rtl/common/*.v rtl/core/*.v rtl/core/IF/*.v rtl/core/ID/*.v rtl/core/EX/*.v rtl/core/MEM/*.v rtl/core/WB/*.v rtl/debug_unit/*.v rtl/debug_unit/uart/*.v tb/debug_unit/debug_unit_tb.v
xelab debug_unit_tb -s sim_debug_unit
xsim sim_debug_unit -runall
```

### 3. Software de Control, Depuración y Juego RPG (Python)

Instalar la única dependencia externa (`pyserial`):

```bash
pip install -r sw/requirements.txt
```

Ejecutar los distintos modos (reemplazar `COM7` por el puerto serie de tu placa, o `/dev/ttyUSB0` en Linux):

```bash
# Interfaz Gráfica de Depuración (GUI)
python sw/main.py --port COM7

# Consola Interactiva (CLI) con traza hexadecimal de tramas UART
python sw/main.py --cli --port COM7 --verbose

# Ensamblador independiente (.asm -> tabla de traducción / .hex)
python sw/main.py --asm sw/programas/demo_1_riesgos_y_saltos.asm

# Juego RPG interactivo ejecutado nativamente en el procesador RISC-V sobre la FPGA
python sw/juego_rpg.py --port COM7
```

---

## Programas de Demostración (`sw/programas/`)

| Programa | Qué verifica |
| :--- | :--- |
| `demo_1_riesgos_y_saltos.asm` | *Forwarding* EX/MEM y MEM/WB, *stall* por *load-use*, *flush* por salto y `AUIPC`. |
| `demo_2_reprogramacion_subpalabra.asm` | Reprogramación dinámica y accesos de sub-palabra (`SB`, `SH`, `SW`, `LBU`, `LHU`, `LW`). |
| `demo_3_bucle_y_subrutina.asm` | Bucles (`BNE`, `BLT`), llamadas y retornos de subrutina con `JAL` y `JALR`. |
| `demo_4_alu_signos_y_shifts.asm` | Operaciones con/sin signo (`SLT`, `SLTU`, `SLTI`, `SLTIU`), shifts (`SLL/SRL/SRA` y variantes `I`) y lógicas (`AND/OR/XOR`). |
| `demo_5_memoria_signo_y_beq.asm` | Extensión de signo en cargas (`LB`, `LH`), `LUI` y saltos `BEQ`, `BGE`, `BLTU`, `BGEU`. |
| `demo_6_juego_duelo_rpg.asm` | Motor completo de combate por turnos (PRNG Xorshift32, daño, críticos, defensa, curación y contraataque) integrado con `sw/juego_rpg.py`. |

---

## Estado del Proyecto

- [x] **Core RISC-V RV32I (5 etapas):** 33 instrucciones implementadas y verificadas.
- [x] **Resolución de Hazards:** *Forwarding* (`EX` e `ID`), *Write-Through*, *Stall* y *Flush*.
- [x] **Debug Unit + UART 115200 8N1:** 10 comandos binarios, reprogramación dinámica y paso a paso sin tocar el clock.
- [x] **Timing Closure en FPGA:** 90 MHz vía `MMCME2_BASE` + `BUFG` (`0` failing endpoints en Artix-7).
- [x] **Toolchain Python & Demos:** Ensamblador, CLI, GUI de depuración, 6 demos `.asm` y juego RPG validado en hardware real.
