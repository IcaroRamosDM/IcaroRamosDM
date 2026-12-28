[![Ícaro Ramos · Engenheiro Eletrônico · O VM8 lê 0xA5 como 10100101 e conta quatro bits em nível alto](assets/trace.svg)](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller)

[English](README.md) · **Português** · [Español](ES.md)　 / 　[LinkedIn](https://www.linkedin.com/in/icaro-ramos-r/) · [E-mail](mailto:icaroelt@gmail.com)

Sou o Ícaro, engenheiro eletrônico. Desenvolvo firmware para placas STM32, simuladores de processadores e ferramentas para testar circuitos. Gosto de tornar visível o que acontece dentro de um sistema, de um desvio no código a um sinal que saiu da faixa permitida por um instante.

### Experimente o byte do cabeçalho

Abra o [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller), selecione **Popcount** e execute com `0xA5`. Troque a entrada por `0xA4`. O que muda na saída?

<details>
<summary>Ver o resultado e acompanhar o laço</summary>

`1010 0101` tem quatro bits em 1. Ao zerar o bit da direita, sobram três em `1010 0100`. A saída muda de `0x04` para `0x03`. No computador, abra **Flowchart** e siga o desvio `JNZ`. O laço continua examinando os oito bits.

O laço passa oito vezes por `JNZ`. Em sete delas, o processador volta ao início do laço. Na última, ele sai. Onde aparecem essas duas contagens?

![Popcount no VM8 Studio, entrada 0xA5, saída 0x04, sete retornos e uma saída do laço](assets/vm8-popcount.png)

</details>

### Da instrução à bancada

| Projeto | Experimente | Acesso |
| :-- | :-- | :-- |
| [RISC-V Studio](https://github.com/IcaroRamosDM/riscv32-studio) | Execute um programa em C passo a passo e compare um desvio com o Assembly gerado. | [Prévia Linux](https://github.com/IcaroRamosDM/riscv32-studio/releases) · [Guia](https://github.com/IcaroRamosDM/riscv32-studio/blob/main/HOW_TO_USE.md) |
| [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) | Monte um programa e acompanhe os registradores da CPU de 8 bits. | [Código](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) · [Downloads](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller/releases) |
| [Sinalis](https://github.com/IcaroRamosDM/Sinalis) | Encontre a primeira amostra fora da faixa de tolerância. | [Downloads](https://github.com/IcaroRamosDM/Sinalis/releases) · [Guia](https://github.com/IcaroRamosDM/Sinalis) |
| [BPCB Studio](https://github.com/IcaroRamosDM/BPCB-Studio) | Desenhe uma sequência de testes de placa e simule antes de exportar. | Editor visual · Código |
| [BPCB](https://github.com/IcaroRamosDM/BPCB) | Execute o pacote exportado e verifique o resultado de cada etapa. | Executor · Código |

### Mais perto do hardware

**STM32F103**　[LoRa / SX127x](https://github.com/IcaroRamosDM/stm32f103-lora-sx127x-driver) · [UART](https://github.com/IcaroRamosDM/stm32f103-uart-driver) · [SPI / MAX7219](https://github.com/IcaroRamosDM/stm32f103-spi-driver) · [I²C / SSD1306](https://github.com/IcaroRamosDM/stm32f103-ssd1306-oled)

**C e Linux**　[Simulador RV32I](https://github.com/IcaroRamosDM/riscv32-simulator) · [Dispositivo de caracteres](https://github.com/IcaroRamosDM/linux-char-device-driver) · [Contador em procfs](https://github.com/IcaroRamosDM/proc_counter)
