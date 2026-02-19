Force / Pressure Sensor Demo

Brief demo project that reads an analog force/pressure sensor (e.g. FSR) on A0 and prints the raw ADC values to Serial. See src/main.cpp for the implementation.

Using CLion

Open the project in CLion.
Recommended to use the Arduino or PlatformIO plugin for flashing and serial monitor support.
Build/run configuration depends on your board/toolchain (Arduino CLI, PlatformIO, or custom CMake).

IDE Version

Tested with CLion 2025.3.2.

Code Overview

Entry: src/main.cpp.
Behavior:
- Initializes Serial at 9600 baud.
- Configures the analog input (A0) and reads the sensor value using analogRead(A0).
- Prints the raw ADC value to the Serial monitor every 500 ms.
Key call: analogRead(A0) then Serial.println(value) followed by delay(500).

Libraries

- Arduino.h (core)

Install via Arduino Library Manager or install appropriate board packages / PlatformIO environment.

Dependencies

- Arduino core for your board (e.g., Arduino AVR, ESP32, ESP8266).
- I2C or other peripheral libraries are not required for this simple analog read example.

Components used with the sensor

- Force-sensitive resistor (FSR) or analog pressure sensor.
- A resistor to form a voltage divider (commonly 10k ohm) unless sensor module provides one.
- Microcontroller board with analog input (Arduino Uno / Nano / Mega, ESP32, etc.).
- Jumper wires and breadboard.

Wiring (typical FSR voltage divider)

- Connect one end of the FSR to VCC (3.3V or 5V depending on your MCU and sensor).
- Connect the other end of FSR to the analog input A0 and to one side of the fixed resistor.
- Connect the other side of the fixed resistor to GND.
- The junction between the FSR and the fixed resistor goes to A0.

Software Requirements

- CLion 2025.3.2
- Arduino toolchain:
  - Arduino IDE or Arduino CLI, or
  - PlatformIO (recommended for integrated build/flash in CLion).
- C/C++ toolchain compatible with chosen board (installed via board support package).

Hardware Requirements

- 3.3V or 5V compatible microcontroller (match sensor voltage).
- Force-sensitive resistor (FSR) or equivalent analog pressure sensor.
- USB cable for programming and power.
- Optional: logic level shifter if MCU voltage differs from sensor/module requirements.

Author-

Ayush1Sikarwar (GitHub)
