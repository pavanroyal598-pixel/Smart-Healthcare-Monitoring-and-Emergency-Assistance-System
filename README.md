# Smart-Healthcare-Monitoring-and-Emergency-Assistance-System#

## Project Overview

The **Smart Healthcare Monitoring and Emergency Assistance System** is an embedded systems project developed using the LPC2129 ARM7 microcontroller. The system continuously monitors patient health parameters such as body temperature and blood oxygen saturation (SpO₂) using sensors.

The measured values are displayed on a 16×2 LCD and UART serial monitor. An LED and buzzer provide alerts whenever the monitored health parameters exceed the predefined safety limits. The internal RTC is used to display real-time date and time.

## Objectives

- To monitor patient body temperature in real time.
- To measure blood oxygen saturation (SpO₂).
- To display health parameters on a 16×2 LCD.
- To maintain real-time date and time using the internal RTC.
- To generate LED and buzzer alerts during abnormal health conditions.

## Hardware Components

| Component | Purpose |
|---|---|
| LPC2129 ARM7 | Main microcontroller |
| LM35 Sensor | Body temperature measurement |
| MAX30102 Sensor | SpO₂ measurement |
| 16×2 LCD | Displays health parameters |
| LED | Visual alert indication |
| Buzzer | Audio alert indication |
| UART | Serial communication |

## Software and Technologies

- Embedded C Programming
- Keil µVision IDE
- Proteus Simulation Software
- ARM7 LPC2129 Microcontroller
- ADC Communication
- I2C Communication
- UART Communication
- Internal RTC

## System Architecture

The system consists of two sensor inputs connected to the LPC2129 ARM7 microcontroller.

- **LM35 Sensor:** Measures body temperature and provides an analog signal to the ADC.
- **MAX30102 Sensor:** Collects red and infrared signals for SpO₂ measurement through I2C communication.
- **LPC2129:** Processes sensor readings and controls the output devices.
- **16×2 LCD:** Displays temperature, SpO₂, date and time.
- **UART:** Sends monitoring information to the serial monitor.
- **LED and Buzzer:** Provide alerts when abnormal conditions are detected.

## Working Principle

1. The LPC2129 microcontroller initializes ADC, LCD, UART, I2C and RTC peripherals.
2. The LM35 sensor measures body temperature, and the ADC converts its analog output into digital values.
3. The MAX30102 sensor collects red and infrared signals to calculate SpO₂ through I2C communication.
4. The processed temperature, SpO₂, date and time are displayed on the LCD and UART serial monitor.
5. The controller continuously checks the measured values against predefined thresholds.
6. If the temperature exceeds 38°C or SpO₂ falls below 85%, the LED and buzzer are activated to indicate an abnormal condition.

## Monitoring and Alert Conditions

| Parameter | Alert Condition | Output |
|---|---|---|
| Temperature | Above 38°C | LED and Buzzer ON |
| SpO₂ | Below 85% | LED and Buzzer ON |

## Key Features

- Real-time body temperature monitoring.
- SpO₂ measurement using the MAX30102 sensor.
- LCD-based patient health monitoring.
- RTC-based date and time display.
- UART serial monitoring.
- Automatic LED and buzzer alerts.
- Modular Embedded C programming.

## Applications

- Basic patient health monitoring.
- Healthcare monitoring prototypes.
- Embedded systems learning and development.
- Medical electronics projects.

## Conclusion

The Smart Healthcare Monitoring and Emergency Assistance System combines temperature and SpO₂ sensing with an LPC2129 ARM7 microcontroller. It provides real-time health information through an LCD and UART serial monitor, maintains date and time using the internal RTC, and generates visual and audible alerts when the configured health thresholds are crossed.

## Technologies Used

`ARM7` `LPC2129` `Embedded C` `ADC` `I2C` `UART` `RTC` `Keil µVision` `Proteus`

---

**Project Domain:** Embedded Systems | ARM7 | Healthcare Electronics
