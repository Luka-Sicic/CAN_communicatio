# CAN Communication — STM32 Node Simulation

CAN bus node firmware for STM32, simulating message transmission and reception between nodes using a circular ring buffer.

Simulated on [Wokwi](https://wokwi.com) · Language: C

## Overview

Real CAN peripherals aren't available in Wokwi simulation, so this project implements a **software-simulated CAN layer** — a circular ring buffer that mimics CAN message queuing behaviour. Each node reads an ADC value, wraps it in a typed message struct, and enqueues it for transmission. The receiver dequeues messages, evaluates the payload, and reacts accordingly (LED + UART log).

The architecture mirrors how a real CAN node operates: periodic transmit, message ID tagging, value-based alerting, and ACK signalling.

## Message Structure

```c
typedef struct {
    uint32_t device_id;    // Node identifier
    uint16_t measurement;  // ADC reading (0–4095, 12-bit)
    uint8_t  led_status;   // LED state flag
} CanMsg;
```

Messages are queued in a circular buffer with a capacity of 8 frames:

```c
typedef struct {
    CanMsg buffer[8];
    uint8_t Head;
    uint8_t Tail;
    uint8_t Count;
} CanBuffer;
```

## Behaviour

| Event | Interval | Action |
|---|---|---|
| ADC sample + transmit | Every 500ms | Reads potentiometer → packages as `CanMsg` → enqueues |
| Message receive | Continuous | Dequeues and evaluates measurement |
| Measurement > 2000 | On receive | Sets PA1 HIGH, prints high-value warning |
| Measurement ≤ 2000 | On receive | Sets PA1 LOW, prints ID + measurement + status |
| ACK signal | Every 1000ms | Prints `ACK sent` over UART |

## Hardware

| Component | Detail |
|---|---|
| MCU | STM32 (HSE clock) |
| ADC | ADC1, 12-bit, CH0 — potentiometer input |
| UART | USART2, 115200 baud — serial logging |
| Alert output | PA1 — HIGH when measurement exceeds threshold |
| Second node | `sketch.ino` — Arduino/Wokwi companion node |

## Files

| File | Description |
|---|---|
| `main.c` | STM32 firmware — CAN buffer, ADC sampling, TX/RX loop |
| `main.h` | HAL includes and pin definitions |
| `sketch.ino` | Wokwi companion node (second CAN participant) |
| `diagram.json` | Wokwi circuit diagram |
| `wokwi-project.txt` | Wokwi project link |
| `CAN.png` | Circuit setup screenshot |

## Author

**Luka Sičić** — [@Luka-Sicic](https://github.com/Luka-Sicic)
