## Overview 🛠️

This is a WIP document. We are adding circuit diagrams etc in the next days.

This is the hardware chapter. It covers the physical components developed, built, or tested in this project.

The assembled Lamp will look like this:

![grafik](https://github.com/user-attachments/assets/2f3ec6de-a577-48fb-b706-0220e882b243)

---

## 3D Printing 📦

3D printing is used to create the following parts:

Front:

<img src="https://github.com/user-attachments/assets/934bf643-c62a-4630-9abe-5aa643333244" style="max-width:200px;">

Back:

<img src="https://github.com/user-attachments/assets/993f00fb-187a-4060-b4b2-2c4b9bea52e7" style="max-width:200px;">

⬇️💾 [Download both in the Repo](https://github.com/starklicht/starklicht-stm32/tree/main/3d-print)

Back:

xxx

---


## Components

*   **Microcontroller:** STM32F401CCU6 Blackpill Board
*   **Display:** 1.3" 128x64 OLED Display (SH1106 Driver)
*   **Bluetooth Module:** HM-10 BLE Module
*   **LEDs:** High-power RGB LEDs - 100W, but up to 150W is possible
*   **Potentiometers:** For manual control of color and brightness
*   **Buttons:** For preset selection and other functions
*   **Fan:** For cooling the LEDs and driver
*   **Current Sensor:** To monitor power consumption
*   **Temperature Sensors:** To monitor the temperature of the LEDs and driver

## Pinout and Wiring

The following table details the pin connections for the Starklicht project on the STM32F401CCU6 Blackpill board.

| Pin | Function | Device | Description |
|---|---|---|---|
| PA0 | ADC1_IN0 | Temperature Sensor | Temperature Sensor for the LEDs |
| PA1 | ADC1_IN1 | Temperature Sensor | Temperature Sensor for the Driver |
| PA2 | ADC1_IN2 | Temperature Sensor | Temperature Sensor (Debug) |
| PA3 | ADC1_IN3 | Temperature Sensor | Temperature Sensor (Debug) |
| PA4 | ADC1_IN4 | Potentiometer | Red Color Adjustment |
| PA5 | ADC1_IN5 | Potentiometer | Green Color Adjustment |
| PA6 | ADC1_IN6 | Potentiometer | Blue Color Adjustment |
| PA7 | ADC1_IN7 | Potentiometer | Master Brightness/Function |
| PA8 | GPIO_Input | Bluetooth Module | Bluetooth State |
| PA9 | USART1_TX | Bluetooth Module | UART Transmit |
| PA10 | USART1_RX | Bluetooth Module | UART Receive |
| PA12 | GPIO_Output | Display | SPI Chip Select |
| PA15 | GPIO_Output | Display | Display D/C |
| PB0 | ADC1_IN8 | Current Sensor | Measures the current consumption |
| PB1 | ADC1_IN9 | Battery | Measures the battery voltage |
| PB3 | SPI1_SCK | Display | SPI Clock |
| PB4 | GPIO_Output | Display | Display Reset |
| PB5 | SPI1_MOSI | Display | SPI MOSI |
| PB6 | TIM4_CH1 | LED | Red LED PWM Control |
| PB7 | TIM4_CH2 | LED | Green LED PWM Control |
| PB8 | TIM4_CH3 | LED | Blue LED PWM Control |
| PB9 | TIM4_CH4 | Fan | Fan PWM Control |
| PB12 | GPIO_Input | Button | Button 4 |
| PB13 | GPIO_Input | Button | Button 3 |
| PB14 | GPIO_Input | Button | Button 2 |
| PB15 | GPIO_Input | Button | Button 1 |
| PC13 | GPIO_Output | LED | On-board LED |