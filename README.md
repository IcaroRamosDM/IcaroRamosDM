[![Ícaro Ramos — Electronics Engineer. Hardware, firmware and verification. Eight traces encode the byte 0xA5 on a virtual VM8 processor.](assets/board.svg)](#user-content-vm8-instruction-trace)

[LinkedIn](https://www.linkedin.com/in/icaro-ramos-r/) · [Email](mailto:icaroelt@gmail.com) · [Processor design and verification](https://github.com/IcaroRamosDM/riscv32-simulator/blob/main/docs/RISCV_UART_PROJECT.md) · [Selected projects](#user-content-selected-projects)

I’m an electronics engineer at **Axtor** in Brazil. I design measurement instruments and diagnostic boards, from schematics and PCB layout through bench validation. I write **C** software for data acquisition, calibration and automated board testing.

### Hardware and instrumentation

I designed a bench instrument to measure very low resistance and inductance and investigated how signal saturation, clock timing and sample alignment affected its readings. For an actuator test system, I integrated an ADC, a DAC and an I/O expander over I²C.

### Digital design and verification

At UNIFEI, I co-designed a five-stage RISC-V processor in **SystemVerilog** with a memory-mapped UART. I built its **UVM** verification environment. One scoreboard compared register and memory writes against a reference model. The other decoded the UART transmit signal and checked the data, byte order and framing.

In [one randomized simulation](https://github.com/IcaroRamosDM/riscv32-simulator/blob/main/docs/RISCV_UART_PROJECT.md#results-reported-in-the-final-work), the two scoreboards checked **415,467 instruction commits and 16 UART bytes** without a mismatch.

### Embedded systems and Linux

I write bare-metal C and startup assembly for Arm Cortex-M microcontrollers. My STM32 projects include interrupt-driven serial I/O and a point-to-point LoRa protocol with acknowledgments and retries. On **Linux**, I develop kernel modules, device drivers and desktop tools in **C and C++** for waveform analysis and processor simulation.

### Selected projects

| Project | Engineering application | Explore |
| :-- | :-- | :-- |
| [RISC-V Studio](https://github.com/IcaroRamosDM/riscv32-studio) | Trace a line of C to its machine instructions and step backward through changes to CPU state. | [Workspace](https://github.com/IcaroRamosDM/riscv32-studio#debugging-workspace) · [Downloads](https://github.com/IcaroRamosDM/riscv32-studio/releases) |
| [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) | Assemble a program for a virtual 8-bit CPU and inspect the branches it takes. | [Source](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) · [Desktop](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller/releases) · [Android](https://play.google.com/store/apps/details?id=com.icaroramos.vm8studio) |
| [Sinalis](https://github.com/IcaroRamosDM/Sinalis) | Find the first sample outside a waveform’s tolerance band and measure the deviation. | [Guide](https://github.com/IcaroRamosDM/Sinalis/blob/main/HOW_TO_USE.md#english) · [Downloads](https://github.com/IcaroRamosDM/Sinalis/releases) |
| [BPCB Studio](https://github.com/IcaroRamosDM/BPCB-Studio) | Design, simulate and debug PCB test sequences before exporting a test package. | [Editor](https://github.com/IcaroRamosDM/BPCB-Studio) · [Guide](https://github.com/IcaroRamosDM/BPCB-Studio/blob/main/HOW_TO_USE.md#english) |
| [BPCB](https://github.com/IcaroRamosDM/BPCB) | Run a test package, inspect measurements and replay the results. | [Runner](https://github.com/IcaroRamosDM/BPCB) · [Guide](https://github.com/IcaroRamosDM/BPCB/blob/main/HOW_TO_USE.md#english) |

### Firmware and systems programming

**STM32F103**　[LoRa / SX127x](https://github.com/IcaroRamosDM/stm32f103-lora-sx127x-driver) · [UART](https://github.com/IcaroRamosDM/stm32f103-uart-driver) · [SPI / MAX7219](https://github.com/IcaroRamosDM/stm32f103-spi-driver) · [I²C / SSD1306](https://github.com/IcaroRamosDM/stm32f103-ssd1306-oled)

**C and Linux**　[RV32I simulator](https://github.com/IcaroRamosDM/riscv32-simulator) · [Character device driver](https://github.com/IcaroRamosDM/linux-char-device-driver) · [procfs counter](https://github.com/IcaroRamosDM/proc_counter) · [Linux diagnostics](https://github.com/IcaroRamosDM/linux-lab)

### VM8 instruction trace

The eight traces in the banner encode `0xA5`. Run **Popcount** in [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) with this input, then change the least significant bit to obtain `0xA4`.

<details>
<summary>Compare the output and the branch counts</summary>

| Input | Binary | Set bits | Output |
| :-- | :-- | --: | :-- |
| `0xA5` | `1010 0101` | 4 | `0x04` |
| `0xA4` | `1010 0100` | 3 | `0x03` |

The result changes by one. The loop still checks eight bit positions. In **Flowchart**, the `JNZ` instruction returns to the loop seven times and exits once for either input.

![VM8 Studio showing seven jumps back to the loop and one exit for the input 0xA5](assets/vm8-popcount.png)

</details>
