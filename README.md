# DC Motor Control with STM32 and Simulink

> **Purpose:** independent project, done on my own initiative to improve my skills in embedded motor control. It is not part of a course or a funded programme.

The project has two parts: closed-loop speed control of a DC motor in Simulink, and driving a real motor with an STM32 board and reading its encoder.

## Hardware

- ST Nucleo-F401RE
- JGA12-N20B 12 V DC motor with encoder
- L298N motor driver
- 12.5 V DC adapter

## Simulation

The Simulink model has an H-bridge, a DC motor and a PI speed controller written in C, with output limits and anti-windup. The speed reference is 600 rpm.

## Firmware

- PWM output on TIM1 at 20 kHz with a fixed duty cycle of about 24%
- Encoder reading on TIM2
- Speed calculation from the encoder count

The firmware runs in **open loop**. The PI controller exists only in the simulation.

## Known limitations

- The speed calculation assumes a 100 ms period, but the main loop also contains a 500 ms delay. The calculated speed is therefore too high and the timing needs to be corrected.
- The next step would be to move the PI controller to the STM32.

## Repository contents

| Folder | Contents |
|---|---|
| `firmware/` | STM32CubeIDE project |
| `simulation/` | Simulink model |
| `media/` | Short video of the motor running |

## Tools

STM32CubeIDE, MATLAB/Simulink
