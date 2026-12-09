# TrailLink

**Flagship senior design · In development**

TrailLink is a Wichita State University senior design project for offline navigation and buddy tracking. It explores how handheld devices can show a user's position and exchange location information when cellular service is unavailable. The prototype is in development.

## Technology

- C++ with Arduino and PlatformIO
- ESP32-S3 and SX1262 radio
- GNSS parsing with TinyGPSPlus
- Display and radio support with U8g2 and RadioLib

## Architecture under development

```mermaid
flowchart LR
    U[User] --> D[TrailLink device]
    D --> N[GNSS navigation and waypoints]
    D --> C[SX1262 LoRa radio]
    D --> I[Display and buttons]
    D --> S[Persistent storage]
```

The firmware includes GNSS parsing, navigation calculations, waypoint storage, a menu-driven interface, and radio support. The diagram is a functional overview, not a wiring diagram.

## Hardware and firmware

The prototype uses a Heltec WiFi LoRa 32 V4.3 (ESP32-S3 and SX1262), an L76K GNSS module, an external SSD1309 display, onboard OLED, and physical buttons. Firmware separates GNSS parsing, navigation, storage, interface and radio services. HOME and six waypoint slots use persistent records; the menu includes navigation, buddy tracking, settings and diagnostics.

The documented setup routes GNSS UART to GPIO39 and the external display's I2C signals to GPIO4 and GPIO6. The wiring document contains conflicting historical gate instructions alongside a newer report of operation: consult its latest evidence and the current configuration together before changing or powering hardware. This summary is not an assembly guide.

The versioned raw-LoRa position packet uses explicit encoding and CRC, with a configured peer allowlist. Packets are unencrypted and unauthenticated. The current validation firmware locks transmission; RX-only initialization succeeded on one board. Two-device exchange, delivery and range have not been demonstrated.

Design targets include 24-hour battery life, 95% message delivery and SOS transmission within 10 seconds. These are targets, not measured results; SOS functionality and battery operation remain to be validated. RF conditions, power, battery life and environmental durability constrain the design.

## Testing and roadmap

1. Resolve the onboard OLED fault and verify the remaining physical controls.
2. Validate the second device and radio exchange under appropriate test conditions.
3. Record field-test conditions, navigation accuracy, range and power measurements.
4. Review ownership, safety, and publication permissions before releasing source and assets.

The project's December 4 validation report records a successful firmware build and 10,437 host checks, observed external display and button operation, GNSS data, and waypoint persistence. These are reported prior results, not tests rerun for this case study. The onboard display fault remains open. Prototype photographs will be added when available.

## Team

TrailLink is a senior design team project. Team member names and individual contributions will be added once confirmed with the team.

TrailLink is a research prototype, not a rescue device. Range, battery life, and RF performance remain to be measured.

