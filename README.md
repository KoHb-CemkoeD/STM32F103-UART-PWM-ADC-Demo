# STM32F103-UART-PWM-ADC-Demo
Educational project for STM32F103C8T6

## Description
In short: a training project for STM32F103C8T6, which:
- reads/writes bytes to Flash;
- sends data via UART once per second;
- controls the PWM duty cycle via UART;
- performs a one-time ADC interrupt on an external signal;
- stores received bytes in a 20-byte ring buffer.

## Table of Contents
1. [Features](#features)
2. [Development Environment](#development-environment)
3. [Algorithm Details](#algorithm-details)
   - [Startup Sequence](#1Startup-Sequence)
   - [Peripheral Configuration](#Peripheral-Configuration)
   - [Main Loop Logic](#Main-Loop-Logic)
   - [Periodic UART Transmission](#Periodic-UART-Transmission)
   - [UART Receive Handler](#UART-Receive-Handler)
   - [External Interrupt → ADC Measurement](#External-Interrupt-ADC-Measurement)
   - [PB2 Input Logic](#PB2-Input-Logic)
4. [Data Flow Summary](#Data-Flow-Summary)
5. [Conclusions](#conclusions)


## Features
- UART2 @9600 8N1, periodic TX + RX → PWM & ring buffer
- PWM output on PA8 (TIM1, 5 kHz)
- External interrupt on PB0 → single ADC1_IN0 conversion
- ADC result stored in global variable on EOC interrupt
- Optional speed-up of UART sending via PB2 input
- Work with internal Flash (read/write specific addresses)

## Development Environment

This project was created and built using the official STM32 development tools:

### STM32CubeMX
Used to generate initialization code for:
- SystemClock configuration (HSE 8 MHz → 72 MHz)
- GPIO: PB0 (EXTI), PB2 (input), PA0 (ADC), PA8 (PWM output)
- UART2 (9600, 8N1)
- TIM1 for PWM (5 kHz)
- ADC1 (single conversion on ADC1_IN0)
- Automatically generated:
  - `.ioc` project file  
  - HAL-based initialization functions (`MX_GPIO_Init`, `MX_USART2_UART_Init`, etc.)

### STM32CubeIDE
Used for:
- Editing the application code (`main.c` and user callbacks)
- Managing project structure and build configuration
- Compiling firmware with the built-in GCC ARM toolchain


## Algorithm Details

### 1. Startup Sequence
- Initialize system clock (HSE 8 MHz → 72 MHz core).
- Configure peripherals: GPIO, UART2, TIM1 (PWM), ADC1, EXTI0.
- Read two bytes from Flash memory:
  - `0x0801AC00`, `0x0801AC01` → store in global variables.
- Write constants to Flash:
  - `0xAA` → `0x0801AC02`
  - `0xEE` → `0x0801AC03`

---

### 2. Peripheral Configuration

#### UART2
- Baud rate: **9600**, 8N1.
- Enable RX interrupt for byte-by-byte handling.

#### PWM (TIM1, PA8)
- PWM frequency: **5 kHz**.
- TIM1 configured in PWM mode.
- Duty cycle updated on every received UART byte.

#### Circular Buffer (20 bytes)
- Array: `uint8_t uartBuffer[20]`.
- Pointer: `uartHead` (0…19), always refers to the last written byte.
- Overwrites oldest data when buffer loops.

#### ADC1 (PA0, ADC1_IN0)
- 12-bit, 12 MHz ADC clock.
- Single-conversion mode.
- End-of-conversion interrupt enabled.

#### External Interrupt EXTI0 (PB0)
- Trigger: **falling edge**.
- Pull-up enabled.
- Used to start a single ADC conversion.

#### Input PB2
- Pull-up enabled.
- Used to switch UART transmission rate.

---

### 3. Main Loop Logic

The main loop performs:
1. Periodic UART transmission of Flash bytes.
2. Polling PB2 to adjust transmission speed.
3. Non-blocking housekeeping logic (if any).

---

### 4. Periodic UART Transmission

- Software timer increments every millisecond.
- When `txPeriodMs` elapsed:
  - Send `flashByte0` and `flashByte1` over UART2.
  - Reset timer.
- Default period: **1000 ms** (1 Hz).
- PB2 pressed (logic 0) → period becomes **500 ms** (2 Hz).

---

### 5. UART Receive Handler

Executed in RX interrupt:
1. Read received byte `rxByte`.
2. Store it into circular buffer.
3. Update PWM duty cycle by writing rxByte (scaled or direct) to the compare register of TIM1 channel.

### 6. External Interrupt → ADC Measurement
EXTI0_IRQHandler (PB0):
- Clear pending EXTI flag.
- Start one-shot ADC conversion on ADC1_IN0.

ADC1_IRQHandler:
- Read 12-bit result.
- Store to global variable adcResult.

### 7. PB2 Input Logic
- If PB2 = 1 → UART TX period = 1000 ms.
- If PB2 = 0 → UART TX period = 500 ms.
- Logic checked in the main loop.

--- 
## Data Flow Summary
| Source             | Destination          | Description                                          |
| ------------------ | -------------------- | ---------------------------------------------------- |
| Flash bytes        | UART TX              | Sent periodically (1–2 times per second)             |
| UART RX            | PWM Compare Register | Received byte sets PWM duty cycle                    |
| UART RX            | Circular Buffer      | Stores last 20 received bytes                        |
| PB0 (falling edge) | ADC Conversion       | External interrupt starts single ADC measurement     |
| ADC Result         | Global Variable      | Accessible in main loop or for debugging/telemetry   |
| PB2 input          | UART TX Period       | Switches between 1 Hz and 2 Hz periodic transmission |

--- 

## Conclusions

This project demonstrates a compact but comprehensive use of STM32F103 peripherals within a single firmware task.  
The design follows a **non-blocking architecture**:  
time-critical operations occur in interrupts, while the main loop handles lightweight periodic logic.  
Although this is primarily an **educational / demonstration project**, it forms a robust foundation for more advanced embedded applications such as:

- closed-loop control systems  
- real-time signal measurement  
- UART-controlled actuators  
- data logging modules  

Further improvements may include CRC checking for UART packets, ADC oversampling, error handling for buffer overflow, and structured communication protocols.

The implemented firmware structure is extendable, modular, and suitable for further experimentation with STM32 microcontrollers.
