## Overview 🛠️

⬇️💾 [Download Hardware files on Cults3D](https://cults3d.com/de/modell-3d/gadget/starklicht)

This is a WIP document. We are adding circuit diagrams etc in the next days.

This is the hardware chapter. It covers the physical components developed, built, or tested in this project.

The assembled Lamp will look like this:

![grafik](https://github.com/user-attachments/assets/2f3ec6de-a577-48fb-b706-0220e882b243)

---

## 3D Printing 📦

3D printing is used to create the following parts:

### Main Housing / Starklicht

Front:

- **LED-HOUSE.3mf**: The front of the Starklicht. Print like this:

<img width="473" alt="grafik" src="https://github.com/user-attachments/assets/96230151-fec7-49fc-895d-f5ccdd608a58" />

- **Back_plate.3mf**: The back Part of the Starklicht. Print like this:

<img width="565" alt="grafik" src="https://github.com/user-attachments/assets/58f8b604-e00a-41d2-8abf-20f5825824f1" />

### Utilities (optional)
- **Bohrschablone.3mf**: Use this for drilling holes into the LED Cooling Unit
- **FAN_Schutz.3mf**: Can be installed on the Fan to protect it
- **Schutz_LED.3mf**: Bowens mount Adapter to put on your Starklicht so you can carry it. Protects the LED
- **SCHUTZGLAS.3mf**: **TODO**


### Printing

We recommend printing with `PLA+` - it is heat resistant and durable enough for the Starklicht!

### Weight, Price for 3D Print

All files combined weigh around 300g. Assuming 1kg of `PLA+` costs 20€, the 3D Print cost is around 6€ for one lamp.

---


## Components

Documentation of all Components.

### PCB

> **Note**: PCB Documentation is work in progress!

The PCB can be ordered with soldered components! [Download Hardware files on Cults3D](https://cults3d.com/de/modell-3d/gadget/starklicht)

To order with Soldered Components, extract `BOM_PAP`. The names are equal to the *Gerber*-Files. Guide: https://jhdpcb.com/blog/essential-pcb-bom-guide/

We have 3 different PCB Types:

### Gerber_PCB_LED_HOLDER.zip - LED Mount

Solder your LED on top of this PCB. Cost: 5€.

<img width="531" alt="grafik" src="https://github.com/user-attachments/assets/458f4083-1af9-4632-ae07-c9b93ecc9560" />

### Gerber_PCB_Black pill PCB.zip - Controller

This is the main Controller Component.

<img width="580" alt="grafik" src="https://github.com/user-attachments/assets/0316a87a-8fef-42f9-9b55-5a24d3606644" />

### Gerber_PCB_Two_stage LED DRIVER.zip - Driver

Single Plug and Play Driver. You need 3x of those. They will be stacked onto the Controller-Component

<img width="225" alt="grafik" src="https://github.com/user-attachments/assets/117126d3-325a-4a7b-a28b-52f53de69ae2" />




### Other stuff
*   **Microcontroller:** STM32F401CCU6 Blackpill Board
*   **Display:** 1.3" 128x64 OLED Display (SH1106 Driver)
*   **Bluetooth Module:** HM-10 BLE Module
*   **LEDs:** High-power RGB LEDs - 100W, but up to 150W is possible
*   **Potentiometers:** For manual control of color and brightness
*   **Buttons:** For preset selection and other functions
*   **Fan:** For cooling the LEDs and driver

| Item | Quantity | Price | Link |
|---|---|---|---|
| LED Chip | 1x | 14,39€ | https://s.click.aliexpress.com/e/_oprMmIw |
| Heatsink | 1x | 12,89€ | https://s.click.aliexpress.com/e/_on2E0BM |
| 80mm Fan | 1x | 4,89€ | https://s.click.aliexpress.com/e/_olkT2km |
| Potentiometer | 4x | 2,35€ | https://s.click.aliexpress.com/e/_onYGbyi |
| Knobs for Potentiometer | 4x | 2,49€ (price for 5) / 0,99€ per piece | https://s.click.aliexpress.com/e/_okDuWls <br> https://s.click.aliexpress.com/e/_opUH0wi |
| On/Off Switch | 1x | 0,61€ | https://de.aliexpress.com/item/1005008207504066.html |
| Program Switch | 4x | (price unknown, link to be updated) | https://s.click.aliexpress.com/e/_opUH0wi |
| V-Mount Adapter | 1x | 16,19€ | https://s.click.aliexpress.com/e/_oClvyRk |
| Alternative: 18V Power Tool Battery (e.g., Bosch, Milwaukee) | (OPTIONAL) | - | - |
| Cables and Connectors for LED and Buttons | approx. 10x | 0,99€ for 10 | https://s.click.aliexpress.com/e/_olKrh9U |
| Optional for quick LED change (RGB + Temp in one cable) | - | 1,99€ | https://s.click.aliexpress.com/e/_opXZgh0 |
| Bluetooth Module (e.g., for app control) | - | 3,99€ | https://s.click.aliexpress.com/e/_oDjaQMS |

Total for additional Components: approx. `62,25€`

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