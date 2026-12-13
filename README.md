
<div align="center">

# 💍 Glucose Ring

### Glucose at a glance, without another screen.

*Screenless, CGM-connected wearable technology.*

[![Status](https://img.shields.io/badge/Status-Working_Prototype-2ea44f?style=for-the-badge)](#-current-working-prototype)
[![Platform](https://img.shields.io/badge/Platform-Android_%7C_ESP32--S3-3DDC84?style=for-the-badge)](#technology-stack)
[![Bluetooth](https://img.shields.io/badge/Connectivity-Bluetooth_LE-0082FC?style=for-the-badge&logo=bluetooth)](#-how-it-works)

**[Overview](#-overview) · [How It Works](#-how-it-works) · [Prototype](#-current-working-prototype) · [Roadmap](#-development-roadmap) · [About Me](#-about-the-creator)**

</div>

---

## 📖 Overview

The **Glucose Ring** is a screenless wearable designed to simplify glucose awareness for people living with diabetes.

Rather than repeatedly checking a phone or smartwatch, users can glance at a small, diffused LED that translates real-time continuous glucose monitor (CGM) data into an intuitive visual indicator.

The initial form factor is a smart ring, but the underlying technology is designed to extend to bracelets, necklaces, sports accessories, and children's wearables.

> **The goal:** Make glucose awareness a natural part of everyday life, rather than another reason to look at a screen.

## 🎯 The Problem

Living with diabetes requires frequent glucose monitoring throughout the day. Traditional monitoring interfaces can be inconvenient, distracting, or impractical during:

- Exercise and athletic activities
- Work and school
- Meetings and social situations
- Everyday activities where checking a screen is inconvenient

The Glucose Ring introduces a more **passive, accessible, and discreet** approach to glucose awareness.

## 💡 How It Works

The wearable receives glucose-status information via Bluetooth Low Energy (BLE) and communicates it through an RGB LED.

### Glucose Indicators

| Indicator | Glucose Status | Range |
| :---: | :--- | :--- |
| 🔴 | **Low** | Below 70 mg/dL |
| 🟢 | **In Range** | 70–179 mg/dL |
| 🔵 | **High** | 180 mg/dL or above |

### Trend Indicators

| LED Behavior | Meaning |
| :--- | :--- |
| Solid color | Stable glucose |
| Blinking color | Rising or falling glucose |
| Dedicated no-data indicator | Disconnected or stale data *(planned)* |

Color communicates the current glucose range, while the LED's behavior communicates whether glucose is stable or changing.

## 🔬 Current Working Prototype

![Prototype](https://img.shields.io/badge/Prototype-Functional-brightgreen)
![CGM](https://img.shields.io/badge/CGM-Dexcom_G7-blue)
![Processing](https://img.shields.io/badge/Processing-Local-orange)

A functional, battery-powered proof of concept has been developed and tested using **live Dexcom G7 glucose readings**.

The prototype demonstrates the complete data pipeline, from CGM readings to wireless visual feedback on a wearable device.

📸 **[View prototype photos and demonstrations on LinkedIn](https://www.linkedin.com/in/nick-russert-08372426a/)**

### System Architecture

```mermaid
flowchart TD
    A["Dexcom G7 CGM"] --> B["Dexcom Android App"]
    B --> C["xDrip+"]
    C --> D["Custom Android App · Kotlin"]
    D -->|Bluetooth Low Energy| E["ESP32-S3 Wearable"]
    E --> F["RGB LED Indicator"]

    F --> G["🔴 Low"]
    F --> H["🟢 In Range"]
    F --> I["🔵 High"]

    style G fill:#dc2626,color:#fff,stroke:#dc2626
    style H fill:#16a34a,color:#fff,stroke:#16a34a
    style I fill:#2563eb,color:#fff,stroke:#2563eb
```

### Technology Stack

| Component | Implementation |
| :--- | :--- |
| 📱 Mobile Application | Kotlin / Android Studio |
| 🧠 Microcontroller | Seeed Studio XIAO ESP32-S3 |
| ⚙️ Firmware | Arduino-based C++ |
| 📶 Wireless Communication | Bluetooth Low Energy (BLE) |
| 🌈 Visual Feedback | WS2812 addressable RGB LEDs |
| 🔋 Power Supply | Rechargeable lithium-polymer battery |
| 📊 Glucose Data Source | Dexcom G7 / xDrip+ |
| 🔒 Data Processing | Local processing without cloud dependency |

### Additional Hardware Research

Independent Bluetooth control of the **Milavan 2.0 commercial smart ring's LED sequence** has also been successfully demonstrated, including its alternating red and green illumination.

This research supports continued exploration of compact, commercially sized wearable hardware.

## 🛠️ Next-Generation Hardware

The next engineering objective is to miniaturize the existing proof of concept into a commercially sized smart ring using custom electronics.

| Component | Design Objective |
| :--- | :--- |
| Microcontroller | Ultra-small, low-power BLE SoC |
| LED | Miniature RGB LED with diffused, outward-facing light |
| Battery | Rechargeable microbattery |
| Power Management | Compact charging circuitry |
| PCB | Custom rigid-flex architecture |
| Antenna | Compact BLE antenna |
| Enclosure | Durable, comfortable wearable housing |

**Potential microcontroller platforms:**

- Renesas DA14531
- Nordic Semiconductor nRF52 series
- Nordic Semiconductor nRF54 series

The primary engineering priorities are miniaturization, power efficiency, wireless reliability, and everyday wearability.

## 👥 Who It's For

The Glucose Ring is designed with a broad range of potential users in mind:

- People with Type 1 or Type 2 diabetes who use CGMs
- Children and teenagers
- Parents and caregivers
- Athletes and physically active individuals
- Anyone seeking a more discreet glucose-awareness experience

## 🚀 Development Roadmap

### Phase 1 — Proof of Concept

- [x] Integrate live Dexcom G7 glucose readings
- [x] Develop custom Android application
- [x] Establish Bluetooth Low Energy communication
- [x] Implement color-coded glucose indicators
- [x] Build functional battery-powered prototype
- [x] Demonstrate independent LED control of commercial ring hardware

### Phase 2 — Hardware Miniaturization

- [ ] Evaluate ultra-low-power BLE microcontrollers
- [ ] Design custom rigid-flex PCB
- [ ] Integrate miniature RGB LED and battery
- [ ] Develop ring-sized enclosure
- [ ] Optimize battery consumption
- [ ] Implement disconnected and stale-data indicators
- [ ] Evaluate wireless reliability and wearable durability

### Phase 3 — Platform Expansion

- [ ] iOS compatibility
- [ ] Additional CGM integrations
- [ ] Customizable glucose thresholds
- [ ] Improved battery life
- [ ] Alternative wearable form factors
- [ ] Explore direct CGM-to-wearable communication through supported manufacturer integrations

## 🔭 Long-Term Vision

The Glucose Ring is intended to evolve beyond a single smart ring into a broader **wearable glucose-awareness platform**.

Potential applications include:

| Form Factor | Potential Application |
| :--- | :--- |
| 💍 Smart Ring | Discreet everyday glucose awareness |
| ⌚ Bracelet | Accessible visual glucose feedback |
| 📿 Necklace | Alternative wearable form factor |
| 🏃 Sports Accessories | Glucose awareness during physical activity |
| 🧸 Children's Wearables | Intuitive, age-appropriate visual feedback |

The long-term objective is to make glucose awareness more seamlessly integrated into everyday life, with less dependence on traditional screens.

## 👨‍💻 About the Creator

**Nick Russert**

As someone living with Type 1 diabetes, I understand firsthand the challenges of constantly monitoring glucose levels throughout the day.

I created the Glucose Ring to explore how embedded systems, mobile software, and wearable technology could make that experience simpler and less intrusive.

This project combines my personal experience with diabetes and my passion for engineering, software development, and hardware innovation.

Of all the projects I have worked on, this is the one I am most proud of.

[![LinkedIn](https://img.shields.io/badge/Connect_on_LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/nick-russert-08372426a/)

## ⚠️ Safety & Disclaimer

The Glucose Ring is an experimental engineering prototype.

It does not independently measure glucose. Instead, it communicates information received from an existing continuous glucose monitoring system.

It is intended as a supplementary glucose-awareness device and is **not a replacement for primary CGM alerts, medical monitoring, or treatment decisions.**

Commercial development will require appropriate safety testing, validation, and regulatory evaluation.

---

<div align="center">

### 💍 Glucose Ring

**Glucose at a glance, without another screen.**

*Built with personal purpose. Driven by engineering.*

Developed by [Nick Russert](https://www.linkedin.com/in/nick-russert-08372426a/)

</div>
