# STM32F407 I2C Communication with BH1750

## Project Overview
This project demonstrates I2C communication between the STM32F407VGT6 microcontroller and the BH1750 ambient light sensor.

The STM32 reads light intensity and displays the measured lux value through UART.

## Hardware Requirements
- STM32F407VGT6 development board
- BH1750 light sensor
- USB cable
- Connecting wires

## Software Requirements
- STM32CubeIDE
- STM32CubeMX
- STM32 HAL Library
- Minicom

## I2C Configuration
- Peripheral: I2C1
- Mode: Master
- Sensor address: 0x23
- Measurement mode: Continuous High Resolution

## UART Configuration
- Peripheral: USART2
- Baud rate: 115200
- Data bits: 8
- Stop bits: 1
- Parity: None

## Working Principle
1. Initialize I2C.
2. Power on the BH1750 sensor.
3. Configure the measurement mode.
4. Read two bytes from the sensor.
5. Convert raw data into lux.
6. Transmit the lux value through UART.

## Project Structure
- Core/Inc – Header files
- Core/Src – Source files
- Drivers – HAL and CMSIS drivers
- STM32CubeMX .ioc file – Peripheral configuration
