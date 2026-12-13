# Car Black Box (PIC18F4580)

Embedded C firmware for a Car Black Box event logging system built on the **PIC18F4580** microcontroller using **MPLAB X IDE** and **XC8**[cite: 8].

## Features
- Real-time dashboard displaying RTC time (`HH:MM:SS`), gear/event state, and ADC-derived speed on a 16x2 CLCD[cite: 8, 11].
- Event logging across gear transitions and collision events into external EEPROM over I2C, with circular buffer indexing for up to 10 entries[cite: 8, 11].
- Menu-driven interface via matrix keypad (`View Log`, `Clear Log`, `Download Log`, `Set Time`)[cite: 8, 11].
- Serial log transfer over UART to a host terminal[cite: 8, 11].

## Hardware & Interfaces
- **MCU:** PIC18F4580[cite: 8]
- **Peripherals:** DS1307 RTC, External EEPROM (I2C), 16x2 CLCD, Matrix Keypad, ADC, UART[cite: 8, 11, 40]
