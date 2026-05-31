# STM32F446RE-GPIO-Driver
Bare-metal GPIO driver for STM32F446RE - register level, no HAL
# STM32F446RE GPIO Driver (Bare-Metal)

Register-level GPIO driver — no HAL, no SPL.

## Features
- GPIO Init/DeInit
- Input/Output Read/Write/Toggle
- EXTI Interrupt (FT, RT, RFT)
- NVIC Priority Configuration

## Files
- `stm32f446xx.h` — MCU peripheral map
- `stm32f446xx_gpio_driver.h/.c` — Driver
- `main.c` — LED toggle example (PA5)
