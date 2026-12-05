# RC_CAR_R02

STM32F411-based RC car with Bluetooth remote control and ultrasonic obstacle avoidance.

## Hardware

| Component | Model | Interface |
|---|---|---|
| MCU | STM32F411RE (Cortex-M4, 100 MHz) | |
| Motor driver | L298N | TIM2 PWM + GPIO (IN1–IN4) |
| Bluetooth | HC-06 | USART1, 9600 bps |
| Ultrasonic | HC-SR04 × 3 (left/center/right) | TIM3/TIM4 input capture |
| Temperature | NTC thermistor | ADC + DMA |
| Gas | MQ135 | ADC + DMA |
| Current/voltage | INA219 | I2C3 |
| LED bar | 74HC595 (8-bit) | GPIO |
| Power | 7.4 V Li-Po | |

## Features

- **Manual mode**: Direction and speed control over Bluetooth
- **Autonomous mode**: Obstacle avoidance state machine using 3 ultrasonic sensors
- **Safety monitoring**: Temperature (warn 50 °C / danger 70 °C), gas (SAFE/WARNING/DANGER), overcurrent slowdown (800 mA)
- **Debug**: Status log over USART2 (115200 bps)

## Commands

| Cmd | Action |
|---|---|
| `F` / `B` | Forward / Backward |
| `L` / `R` | Left / Right |
| `S` | Stop |
| `A` / `M` | Autonomous / Manual mode |

## Source (`Core/Src`)

| File | Role |
|---|---|
| `main.c` | Main loop, UART command handling, mode switching |
| `car.c` | High-level drive API (direction + % speed) |
| `direction.c` / `speed.c` | Motor direction GPIO / PWM duty |
| `autodrive.c` | Obstacle avoidance state machine |
| `ultrasonic.c` | Non-blocking HC-SR04 ranging |
| `temp.c` / `gas.c` / `ina219.c` | Safety sensors |
| `ledbar.c` | 74HC595 LED bar |
| `delay.c` | µs delay (TIM11) |

## Environment

STM32CubeIDE · C (STM32 HAL) · ST-LINK V2
