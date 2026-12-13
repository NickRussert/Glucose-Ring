# Glucose-Ring

Glucose Ring — Glucose at a Glance
Screenless, CGM-connected wearable technology
The Glucose Ring is a wearable device that simplifies glucose awareness for people living with diabetes. Instead of constantly checking a phone or smartwatch, it translates real-time continuous glucose monitor (CGM) data into a simple, discreet colored light.
Built by Nick Russert — I live with type 1 diabetes, and this is the project I'm most proud of. Photos and videos of the prototype are on my LinkedIn.
The initial concept is a smart ring with a small, diffused LED on its exterior. The underlying technology could also be incorporated into bracelets, necklaces, sports accessories, and children's wearables.
The Problem
Managing diabetes requires frequent glucose monitoring throughout the day. Checking a phone or smartwatch can be inconvenient, distracting, or impractical during exercise, work, social situations, and everyday activities. The Glucose Ring makes glucose awareness more passive, accessible, and discreet.
How It Works
The wearable receives glucose-status information through Bluetooth Low Energy (BLE) and communicates it using a single RGB LED.
Glucose Level
Visual Indicator
Low — Below 70 mg/dL
Red
In Range — 70–179 mg/dL
Green
High — 180 mg/dL or above
Blue
Rising or Falling
Blinking range color
Stable
Solid range color
Disconnected or Stale Data
Dedicated no-data indicator (planned)
Current Working Prototype
A functional, battery-powered proof of concept, developed and tested using live Dexcom G7 glucose readings.
Data flow:
Dexcom G7 → Dexcom Android App → xDrip+ → Custom Android App → Bluetooth → Wearable → RGB LED
Technology:
Custom Android application written in Kotlin using Android Studio
Seeed Studio XIAO ESP32-S3 microcontroller
Arduino-based C++ firmware
Bluetooth Low Energy communication
WS2812 addressable RGB LEDs
Rechargeable lithium-polymer battery
Local glucose-data processing without requiring an internet connection
Additional research has successfully demonstrated independent Bluetooth control of the Milavan 2.0 commercial smart ring's alternating red and green LED sequence.
Next-Generation Hardware
The next objective is to miniaturize the existing technology into a commercially sized smart ring using custom electronics: an ultra-small, low-power BLE microcontroller, miniature RGB LED, rechargeable microbattery, custom rigid-flex PCB, compact antenna, charging circuitry, and a durable enclosure with an outward-facing diffused light.
Potential Bluetooth chip platforms include the Renesas DA14531 and Nordic Semiconductor nRF52/nRF54 families.
Target Users
People with Type 1 or Type 2 diabetes who use CGMs, children and teenagers, parents and caregivers, athletes, and individuals seeking a more discreet way to maintain glucose awareness.
Long-Term Vision
Develop the Glucose Ring into a wearable glucose-awareness platform rather than a single ring product. Future development could include iOS compatibility, additional CGM integrations, customizable glucose thresholds, improved battery life, and direct CGM-to-wearable communication through supported manufacturer integrations, eliminating the need for a nearby phone.
Safety and Product Positioning
The Glucose Ring does not measure glucose independently. It communicates information received from an existing CGM and is intended as a supplementary glucose-awareness device, not a replacement for primary CGM alerts, medical monitoring, or treatment decisions. Commercial development will require appropriate safety testing and regulatory evaluation.
Glucose Ring — glucose at a glance, without another screen.
