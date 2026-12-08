# Embedded Environmental Data Logger

A modular STM32-based temperature monitoring and logging project featuring timer-driven sampling, RTC timestamping, scheduled UART uploads, and a circular log buffer.

![MCU](https://img.shields.io/badge/MCU-STM32F103-blue)
![Language](https://img.shields.io/badge/Language-C-green)
![Driver](https://img.shields.io/badge/Driver-STM32%20HAL-orange)
![Status](https://img.shields.io/badge/Status-Documentation%20Draft-yellow)

> **Project status:** This package contains the project documentation and repository structure. The firmware source files and test evidence were not included in the material provided, so this ZIP is a GitHub-ready documentation package—not a complete, buildable firmware release. Add and verify the actual source files before describing the implementation as production-ready.

---

## Overview

This project is an embedded-systems practice project for the STM32F103 microcontroller. The intended system samples temperature at minute intervals, timestamps readings using a real-time clock, stores them in a circular buffer, and sends pending records to a PC over USART at scheduled times.

The design is organized into separate modules for temperature acquisition, logging, scheduling, and UART command handling.

## Intended Features

- **Timer-driven sampling:** a hardware timer requests a measurement every 60 seconds.
- **ADC averaging:** multiple ADC conversions are averaged to reduce measurement noise.
- **RTC timestamping:** readings are associated with date and time information.
- **Scheduled uploads:** pending records are sent over USART at configurable daily times.
- **Circular buffer:** a fixed-size buffer stores up to 720 records.
- **Runtime configuration:** a `SETSCHEDULE` command changes upload hours.
- **Manual upload:** an `UPLOAD` command requests immediate transmission.
- **Status reporting:** a `STATUS` command reports logger state.

> These are the intended design features described for the project. Confirm each feature against the actual firmware and hardware before treating it as implemented or tested.

---

## System Architecture

```text
                       STM32F103
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│  TIM3 ──> Sampling flag ──> Temperature acquisition         │
│                                      │                      │
│                                      v                      │
│                               Log current reading           │
│                                      │                      │
│                                      v                      │
│                               Circular buffer                │
│                                      │                      │
│  RTC alarm ──> Upload scheduler ─────┤                      │
│                                      v                      │
│  USART <──> UART command parser <──> Upload pending records │
│                                                             │
│  ADC1 internal temperature sensor (Channel 16)              │
└─────────────────────────────────────────────────────────────┘
```

## Hardware Requirements

| Component | Specification |
|---|---|
| Microcontroller | STM32F103, ARM Cortex-M3 |
| Debugger/programmer | ST-Link V2 |
| PC interface | USB-to-UART adapter connected to USART1 |
| Power | Regulated supply appropriate for the board |

The design description uses the STM32 internal temperature sensor on ADC channel 16. This sensor measures the MCU die temperature, not ambient room temperature. Board self-heating and device-to-device variation can affect readings.

For ambient temperature monitoring, use a suitable external sensor such as an SHT30 or another calibrated sensor.

---

## Technical Design

### 1. Timer-driven sampling

The timer interrupt should do minimal work: set a flag and return. The main loop can then perform ADC acquisition and logging without keeping the processor inside an interrupt handler.

The timer period must be calculated from the actual timer input clock:

```text
Update frequency = TIMxCLK / ((PSC + 1) × (ARR + 1))
```

For a 60-second interval, configure the prescaler and auto-reload register so that the resulting update period is 60 seconds. Verify the timer clock because STM32 timer clocks can differ from the APB peripheral clock depending on the clock-tree configuration.

### 2. ADC acquisition

The internal temperature sensor is available through ADC channel 16 on applicable STM32F103 devices. The ADC must be configured according to the specific MCU datasheet and reference manual, including the required sampling time.

A commonly used first-order conversion form is:

```c
temperature_c = (V25 - sensor_voltage) / avg_slope + 25.0f;
```

The values for `V25` and `avg_slope` are device-family-specific typical values. Use the exact datasheet for the selected STM32 part and account for calibration limitations. Averaging can reduce random noise, but it does not remove systematic error or make the internal sensor an ambient-temperature sensor.

### 3. RTC and upload scheduling

The RTC is intended to provide timestamps and schedule upload events. The firmware should define how calendar time is maintained, how backup power is supplied, and how invalid or reset time is detected.

Example default upload hours:

```c
uint8_t upload_hours[3] = {8, 13, 18};
```

Example command:

```text
SETSCHEDULE 9 14 19
```

Validate that each hour is in the range `0`–`23`, and decide whether duplicate hours should be accepted. Re-arm the next alarm after a schedule change.

### 4. Log record and circular buffer

Example record layout:

```c
typedef struct {
    uint32_t timestamp;    /* Seconds from a defined epoch */
    int16_t  temperature;  /* Temperature in 0.1 °C units */
    uint8_t  uploaded;     /* 1 = transmitted */
    uint8_t  reserved;
} LogEntry_t;
```

At 8 bytes per entry, 720 records require 5,760 bytes, excluding buffer-management metadata. Confirm the memory budget for the selected STM32F103 variant.

A RAM circular buffer loses its contents when power is removed. Persistent logging requires a deliberate storage design, such as external flash, an SD card, or carefully managed internal flash.

### 5. UART command reference

| Command | Description | Example |
|---|---|---|
| `SETSCHEDULE h1 h2 h3` | Configure three daily upload hours | `SETSCHEDULE 9 14 19` |
| `UPLOAD` | Send pending records | `UPLOAD` |
| `STATUS` | Report logger status | `STATUS` |

Define the UART baud rate, framing, line ending, response format, maximum command length, and error responses in the firmware documentation.

---

## Suggested Repository Structure

```text
.
├── Core/
│   ├── Inc/
│   │   ├── command.h
│   │   ├── logger.h
│   │   ├── scheduler.h
│   │   └── temperature.h
│   └── Src/
│       ├── command.c
│       ├── logger.c
│       ├── scheduler.c
│       └── temperature.c
├── Drivers/
├── README.md
├── LICENSE
└── .gitignore
```

The `Core` and `Drivers` directories are placeholders in this ZIP. Add the generated STM32CubeIDE project files, HAL drivers, startup code, linker script, and application source before attempting to build.

## Validation Checklist

Record measured results and test conditions before marking these items complete:

- [ ] Confirm timer interval using the actual clock configuration.
- [ ] Verify ADC channel, sampling time, conversion formula, and sensor accuracy.
- [ ] Verify RTC time retention across a power cycle.
- [ ] Test scheduled uploads, manual uploads, and missed-event recovery.
- [ ] Test command parsing with invalid, incomplete, and oversized commands.
- [ ] Test circular-buffer wraparound and define the overwrite policy.
- [ ] Test UART transmission errors and duplicate-upload handling.
- [ ] Confirm whether records survive power loss.

Do not claim specific accuracy, drift, reliability, or performance figures unless supported by repeatable measurements and recorded test conditions.

## Possible Future Enhancements

- External temperature/humidity sensor such as SHT30
- SD-card or external-flash storage for power-loss persistence
- CRC checks for stored and transmitted records
- Watchdog-based recovery
- Wi-Fi connectivity and MQTT/cloud integration
- CSV export and a PC-side visualization dashboard
- Low-power sleep modes

## Author

**Badhan Md Mosanna**  
Student ID: `2330130223`  
School of Artificial Intelligence & Computer Science

Originally developed as a Comprehensive Practice of Embedded System project and prepared as a portfolio repository.

## License

This project is released for educational and portfolio purposes. See [LICENSE](LICENSE).

---

If you find the project useful, feel free to star the repository.
