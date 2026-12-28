[![Ícaro Ramos · Electronic Engineer · VM8 reads 0xA5 as 10100101 and counts four set bits](assets/trace.svg)](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller)

**English** · [Português](PT-BR.md) · [Español](ES.md)　 / 　[LinkedIn](https://www.linkedin.com/in/icaro-ramos-r/) · [Email](mailto:icaroelt@gmail.com)

I’m Ícaro, an electronic engineer in Brazil. I write firmware for STM32 boards, build processor simulators and develop tools for testing electronics. My favorite part is making an invisible event easy to inspect, whether it’s a branch taken by a CPU or a brief excursion on a signal trace.

### Try the byte in the header

Open [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller), select **Popcount** and run it with `0xA5`. Then change the input to `0xA4`. What changes in the output?

<details>
<summary>Reveal the result and trace the loop</summary>

`1010 0101` has four ones. Clearing the least significant bit gives `1010 0100`, with three. The result changes from `0x04` to `0x03`. On the desktop, open **Flowchart** and follow the `JNZ` branch. The loop still checks all eight bits.

The loop runs eight times. At `JNZ` the processor jumps back seven times and exits once. Can you find those two counts in the diagram?

![Popcount in VM8 Studio, 0xA5 in, 0x04 out, seven jumps and one exit](assets/vm8-popcount.png)

</details>

### From an instruction to a test bench

| Project | Something you can try | What’s here |
| :-- | :-- | :-- |
| [RISC-V Studio](https://github.com/IcaroRamosDM/riscv32-studio) | Step through C and compare a branch with the generated Assembly. | [Linux preview](https://github.com/IcaroRamosDM/riscv32-studio/releases) · [Guide](https://github.com/IcaroRamosDM/riscv32-studio/blob/main/HOW_TO_USE.md) |
| [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) | Assemble a short program and follow registers on an 8-bit CPU. | [Source](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) · [Desktop releases](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller/releases) |
| [Sinalis](https://github.com/IcaroRamosDM/Sinalis) | Locate the first sample outside a waveform’s tolerance band. | [Downloads](https://github.com/IcaroRamosDM/Sinalis/releases) · [Guide](https://github.com/IcaroRamosDM/Sinalis) |
| [BPCB Studio](https://github.com/IcaroRamosDM/BPCB-Studio) | Design a PCB test sequence and simulate it before exporting. | Visual editor · Source |
| [BPCB](https://github.com/IcaroRamosDM/BPCB) | Run the exported test package and inspect each result. | Test runner · Source |

### Closer to the hardware

**STM32F103**　[LoRa / SX127x](https://github.com/IcaroRamosDM/stm32f103-lora-sx127x-driver) · [UART](https://github.com/IcaroRamosDM/stm32f103-uart-driver) · [SPI / MAX7219](https://github.com/IcaroRamosDM/stm32f103-spi-driver) · [I²C / SSD1306](https://github.com/IcaroRamosDM/stm32f103-ssd1306-oled)

**C & Linux**　[RV32I simulator](https://github.com/IcaroRamosDM/riscv32-simulator) · [Character device](https://github.com/IcaroRamosDM/linux-char-device-driver) · [procfs counter](https://github.com/IcaroRamosDM/proc_counter)
