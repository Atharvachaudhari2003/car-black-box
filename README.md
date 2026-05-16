# Car Black Box System

## Overview
The Car Black Box System is an embedded systems project developed using Embedded C on a PIC microcontroller. The system records important vehicle parameters such as speed changes, gear transitions, and collision-related events along with accurate timestamps. Similar to an aircraft black box, this system helps in monitoring vehicle activity and analyzing events during abnormal conditions.

---

## Features

- Real-time display of speed, gear position, and time on CLCD
- Event logging with timestamp support
- RPM-based smart event recording
- EEPROM storage for saving logs
- UART communication for serial log extraction
- Menu-driven user interface using matrix keypad
- Circular buffer implementation for efficient memory management
- RTC integration for accurate time tracking

---

## Hardware Components

- PIC Microcontroller
- CLCD Display
- Matrix Keypad
- DS1307 RTC Module
- EEPROM
- ADC Module
- UART Serial Interface

---

## Software & Technologies

### Programming Language
- Embedded C

### Communication Protocols
- I²C
- UART

### Concepts Used
- State Machine Architecture
- Circular Buffer
- Peripheral Interfacing
- Real-Time Embedded Systems

---

## Functionalities

### Live Monitoring
Displays:
- Current Time
- Vehicle Speed
- Gear Position

### Event Recording
Stores events only when RPM variation exceeds ±5 units to reduce unnecessary memory writes.

### Log Management
- View stored logs
- Download logs via UART
- Clear stored records
- Modify system time

### Memory Optimization
Maintains only the latest 10 records using circular buffering.

---

## Project Workflow

1. Read vehicle speed using ADC
2. Get current time from DS1307 RTC
3. Display live data on CLCD
4. Detect significant RPM changes
5. Store event data in EEPROM
6. Access logs using keypad menu
7. Download logs through UART

---

## Key Learnings

- Embedded C programming
- Register-level peripheral control
- I²C and UART communication
- EEPROM memory handling
- Real-time data logging systems
- State machine implementation

---

## Future Improvements

- GPS integration for location tracking
- GSM module for accident alerts
- SD card support for larger storage
- IoT cloud monitoring
- Mobile application integration

---

## Author

Developed as part of Embedded Systems training at Emertxe Information Technologies.
