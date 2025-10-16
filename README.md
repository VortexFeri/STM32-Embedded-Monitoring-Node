# Distributed Real-Time Embedded Monitoring Node

This project implements a distributed embedded system based on *FreeRTOS* running on an [*STM32F446RE Nucleo Board*](https://www.st.com/resource/en/reference_manual/dm00135183.pdf).  
It provides real-time acquisition, processing, and communication between independent tasks simulating multiple CAN-connected nodes.  
## Parts:
- STM32F446RE Nucleo Board
- SN65HVD230 (for driving output CAN_H/L signals) + USB-CAN adapter
- BME280 for temperature/humidity (SPI)
- ICM-42688 for vibration  (SPI)
## Tasks:
- filter and compute RMS, averages, and alarm thresholds  
- communication tasks exchange messages over CAN (via SN65HVD230 transceiver)
- actuator task receives CAN messages
> Future development:
>  Communication task could expose data to a PC Gateway through USB-CAN and show it in Python Web Dashboard
## Actuator control (examples)
- PWM fan - for high temp
- LEDs - for system status
- buzzer - for alerts
