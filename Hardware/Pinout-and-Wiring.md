## Pinout and Wiring

The following table details the pin connections for the Starklicht project on the STM32F401CCU6 Blackpill board.

| Pin | Function | Device | Description |
|---|---|---|---|
| PA0 | ADC1_IN0 | [[Temperature Sensor|Components]] | Temperature Sensor for the LEDs |
| PA1 | ADC1_IN1 | [[Temperature Sensor|Components]] | Temperature Sensor for the Driver |
| PA2 | ADC1_IN2 | Temperature Sensor | Temperature Sensor (Debug) |
| PA3 | ADC1_IN3 | Temperature Sensor | Temperature Sensor (Debug) |
| PA4 | ADC1_IN4 | [[Potentiometer|Components]] | Red Color Adjustment |
| PA5 | ADC1_IN5 | [[Potentiometer|Components]] | Green Color Adjustment |
| PA6 | ADC1_IN6 | [[Potentiometer|Components]] | Blue Color Adjustment |
| PA7 | ADC1_IN7 | [[Potentiometer|Components]] | Master Brightness/Function |
| PA8 | GPIO_Input | [[Bluetooth Module|Components]] | Bluetooth State |
| PA9 | USART1_TX | [[Bluetooth Module|Components]] | UART Transmit |
| PA10 | USART1_RX | [[Bluetooth Module|Components]] | UART Receive |
| PA12 | GPIO_Output | [[Display|Components]] | SPI Chip Select |
| PA15 | GPIO_Output | [[Display|Components]] | Display D/C |
| PB0 | ADC1_IN8 | [[Current Sensor|PCBs]] | Measures the current consumption |
| PB1 | ADC1_IN9 | Battery | Measures the battery voltage |
| PB3 | SPI1_SCK | [[Display|Components]] | SPI Clock |
| PB4 | GPIO_Output | [[Display|Components]] | Display Reset |
| PB5 | SPI1_MOSI | [[Display|Components]] | SPI MOSI |
| PB6 | TIM4_CH1 | [[LED|Components]] | Red LED PWM Control |
| PB7 | TIM4_CH2 | [[LED|Components]] | Green LED PWM Control |
| PB8 | TIM4_CH3 | [[LED|Components]] | Blue LED PWM Control |
| PB9 | TIM4_CH4 | [[Fan|Components]] | Fan PWM Control |
| PB12 | GPIO_Input | [[Button|Components]] | Button 4 |
| PB13 | GPIO_Input | [[Button|Components]] | Button 3 |
| PB14 | GPIO_Input | [[Button|Components]] | Button 2 |
| PB15 | GPIO_Input | [[Button|Components]] | Button 1 |
| PC13 | GPIO_Output | LED | On-board LED |
