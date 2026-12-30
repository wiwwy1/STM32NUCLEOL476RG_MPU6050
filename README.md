
STM32L476RG I2C Driver for MPU-6050 and Readout via UART
<img width="3000" height="4000" alt="1" src="https://github.com/user-attachments/assets/77c56313-a1fb-440a-a471-af6dbb38664c" />



In this project an STM32L476RG was used to acquire measurements via I2C from the MPU-6050 sensor.

The firmware was written in C (Core/Src/main.c) on the STM32CubeIDE with reference to the Register Map and description, as well as the product specification of the sensor, without using external libraries.

First the sensor was woken up from sleep mode and configured, and then the measurements are read out continuously via UART on the PC.



Hardware \& Wiring



• Microcontroller: STM32 NUCLEO L476RG

• Sensor: MPU-6050 sensor

• I2C1 Connections: PB8 -> SCL, PB9 -> SDA, 3V3 -> VCC, GND -> GND

• UART Telemetry: USART2 at 115200 Bits/s send data to the PC



Register Configuration (RM-MPU-6000A)



• 0x75 (WHO\_AM\_I): Asking if the sensor is MPU-6050 (0x68)

• 0x6B (PWR\_MGMT\_1): Accessing the register to wake up the sensor with 0x00 from its default sleep mode

• 0x1A (CONFIG): 44 Hz digital Low Pass filter (0x03) to reduce high frequent noise

• 0x19 (SMPLRT\_DIV): With 0x09 set internal sample rate to 100 Hz

• 0x1C \& 0x1B: Kept at power-on defaults (±2g accelerometer range and ±250 °/s gyroscope range)

• 0x3B–0x48: Reading 14 bytes to get the measurements of the sensor (Accel, Temp, Gyro)



Sample Live Output



text

Sensor ID: 0x68

MPU - 6050 Awake \& Ready!

A\[g]: -0.95, 0.28, -0.16 |T\[Celsius]: 25.6 | G\[dps]: 2.0, 1.8, 1.4

A\[g]: -0.94, 0.28, -0.17 |T\[Celsius]: 25.6 | G\[dps]: 2.1, 1.8, 1.7

A\[g]: -0.94, 0.28, -0.17 |T\[Celsius]: 25.6 | G\[dps]: 2.2, 1.9, 1.8

A\[g]: -0.95, 0.28, -0.16 |T\[Celsius]: 25.6 | G\[dps]: 1.9, 1.9, 1.4

A\[g]: -0.94, 0.28, -0.16 |T\[Celsius]: 25.6 | G\[dps]: 2.1, 1.4, 1.8

A\[g]: -0.95, 0.28, -0.17 |T\[Celsius]: 25.6 | G\[dps]: 2.2, 1.4, 1.7

A\[g]: -0.94, 0.28, -0.16 |T\[Celsius]: 25.6 | G\[dps]: 2.0, 1.6, 1.4

A\[g]: -0.94, 0.28, -0.16 |T\[Celsius]: 25.6 | G\[dps]: 2.0, 1.6, 1.4

Verwende Code mit Vorsicht.



Notes \& Troubleshooting



• For HAL I2C functions the 7-bit address (0x68) has to be shifted left by 1 (0x68 << 1).

• Each measurement is split into two 8-bit registers (high and low byte), so I combined them into a signed 16-bit integer (int16\_t)((high << 8) | low) before dividing by the sensitivity values (16384.0f, 340.0f, 131.0f).

• snprintf printed blank spaces for floats until Use float with printf from newlib-nano was activated in the MCU settings.

