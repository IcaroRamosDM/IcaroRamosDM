[![Ícaro Ramos · Ingeniero electrónico · VM8 lee 0xA5 como 10100101 y cuenta cuatro bits a uno](assets/trace.svg)](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller)

[English](README.md) · [Português](PT-BR.md) · **Español**　 / 　[LinkedIn](https://www.linkedin.com/in/icaro-ramos-r/) · [Correo](mailto:icaroelt@gmail.com)

Soy Ícaro, ingeniero electrónico en Brasil. Desarrollo firmware para placas STM32, simuladores de procesadores y herramientas para probar circuitos. Me gusta mostrar lo que ocurre dentro de un sistema, desde un salto en el código hasta una señal que supera el límite durante un instante.

### Prueba el byte de la cabecera

Abre [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller), selecciona **Popcount** y ejecuta el programa con `0xA5`. Cambia la entrada por `0xA4`. ¿Qué cambia en la salida?

<details>
<summary>Ver el resultado y seguir el bucle</summary>

`1010 0101` tiene cuatro unos. Al poner a cero el bit de la derecha quedan tres en `1010 0100`. El resultado cambia de `0x04` a `0x03`. En el ordenador, abre **Flowchart** y sigue el salto `JNZ`. El bucle sigue examinando los ocho bits.

El bucle pasa ocho veces por `JNZ`. El procesador vuelve al inicio siete veces y sale una vez. ¿Dónde se ven ambas cifras?

![Popcount en VM8 Studio, entrada 0xA5, salida 0x04, siete saltos y una salida del bucle](assets/vm8-popcount.png)

</details>

### De la instrucción al banco de pruebas

| Proyecto | Qué puedes probar | Acceso |
| :-- | :-- | :-- |
| [RISC-V Studio](https://github.com/IcaroRamosDM/riscv32-studio) | Ejecuta código C paso a paso y compara un salto con el ensamblador generado. | [Versión preliminar para Linux](https://github.com/IcaroRamosDM/riscv32-studio/releases) · [Guía](https://github.com/IcaroRamosDM/riscv32-studio/blob/main/HOW_TO_USE.md) |
| [VM8 Studio](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) | Ensambla un programa y observa los registros de una CPU de 8 bits. | [Código](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller) · [Descargas](https://github.com/IcaroRamosDM/virtual-8bit-microcontroller/releases) |
| [Sinalis](https://github.com/IcaroRamosDM/Sinalis) | Localiza la primera muestra fuera de la banda de tolerancia. | [Descargas](https://github.com/IcaroRamosDM/Sinalis/releases) · [Guía](https://github.com/IcaroRamosDM/Sinalis) |
| [BPCB Studio](https://github.com/IcaroRamosDM/BPCB-Studio) | Diseña y simula una secuencia de pruebas antes de exportarla. | Editor visual · Código |
| [BPCB](https://github.com/IcaroRamosDM/BPCB) | Ejecuta el paquete exportado y revisa cada resultado. | Ejecutor · Código |

### Más cerca del hardware

**STM32F103**　[LoRa / SX127x](https://github.com/IcaroRamosDM/stm32f103-lora-sx127x-driver) · [UART](https://github.com/IcaroRamosDM/stm32f103-uart-driver) · [SPI / MAX7219](https://github.com/IcaroRamosDM/stm32f103-spi-driver) · [I²C / SSD1306](https://github.com/IcaroRamosDM/stm32f103-ssd1306-oled)

**C y Linux**　[Simulador RV32I](https://github.com/IcaroRamosDM/riscv32-simulator) · [Dispositivo de caracteres](https://github.com/IcaroRamosDM/linux-char-device-driver) · [Contador en procfs](https://github.com/IcaroRamosDM/proc_counter)
