# C3-Mini-MICS-6814-Gas-Sensor-Plug-n-Play

<p>
  <img src="./MICS-6814%20Adapter%20front.png" alt="MICS-6814 Adapter front" width="48%" />
  <img src="./MICS-6814%20Adapter%20back.png" alt="MICS-6814 Adapter back" width="48%" />
</p>


Interfacing the **MICS-6814 Triple MOS Gas Sensor Module** with the **ESP32-C3 Mini**.

This repository is intended to help anyone, including a complete beginner, understand:

- what this piggyback does
- how to connect it
- how to power it
- how to test it
- where it can be used
- what software is required



## 1. Overview

The **MICS-6814** is a **triple MOS gas sensor** module commonly used to observe the presence or variation of gases such as:

- **Carbon Monoxide (CO)**
- **Ammonia (NH₃)**
- **Nitrogen Dioxide (NO₂)**

This piggyback PCB adapts the module neatly to the **ESP32-C3 Mini**, making the wiring cleaner, more reliable, and easier to reproduce.

The board is designed so that the three gas output channels from the sensor module are brought directly to the selected GPIO pins of the **C3-Mini**.


## 2. Board Identity

- **Board Name:** C3-Mini MICS-6814 Gas Sensor Plug n Play
- **Version:** V1.2
- **Target Controller:** ESP32-C3 Mini / ESP8266 D1 Mini 
- **Sensor Module:** MICS-6814 Triple MOS Gas Sensor Module


## 3. What This Plug n Play Adapter Does

This adapter board:

- provides a compact mounting arrangement for the MICS-6814 module
- maps the module outputs to the ESP32-C3 Mini
- simplifies prototyping and testing
- reduces loose jumper wiring
- makes documentation and reuse easier

It is especially useful for:

- hardware prototyping
- sensor testing
- educational projects
- air quality experiments
- embedded systems demonstrations


## 4. Pin Mapping

The MICS-6814 module is mapped to the ESP32-C3 Mini as follows:

| MICS-6814 Module Pin | Function | ESP32-C3 Mini Pin | ESP8266 D1 Mini |
|---|---|---|---|
| +5V | Power input | 5V | 5V |
| GND | Ground | GND | GND |
| CO | Carbon Monoxide output | GPIO1 | GPIO14 |
| NH3 | Ammonia output | GPIO0 | GPIO12 |
| NO2 | Nitrogen Dioxide output | GPIO4 | GPIO13 |


## 5. Schematic layout
[See Schematic](./MICS-6814%20Adapter%20Schematic.pdf)

 ## 6. Example Usage 
 MiCS-6814 adapter with a C3 Mini and a 0.96" OLED showing live CO, NH3, and NO2 values. 
 
 ![S MiCS-6814 adapter with a C3 Mini and a 0.96" OLED showing live CO, NH3, and NO2 values.](./MICS%206814%20C3%20Mini%20OLED%20Display%20Example.jpeg)

 ## 7. SGX SENSORTECH support files
[SGX SENSORTECH Datasheet](https://www.sgxsensortech.com/content/uploads/2015/02/1143_Datasheet-MiCS-6814-rev-8.pdf)

## 8. License
[MIT License](./LICENSE)

 
## 9. Connection Summary

### Sensor to ESP32-C3 Mini

- `+5V  -> 5V`
- `GND  -> GND`
- `CO   -> GPIO1`
- `NH3  -> GPIO0`
- `NO2  -> GPIO4`
  
 ## 10. Arduino Test Code

## Also include this `software/arduino/MICS6814_Basic_Test/MICS6814_Basic_Test.ino`

```cpp
/*
  MICS-6814 Basic Test for ESP32-C3 Mini

  Pin Mapping:
  CO   -> GPIO1
  NH3  -> GPIO0
  NO2  -> GPIO4
  VCC  -> 5V
  GND  -> GND

  This sketch reads raw values from the sensor channels.
  These values are useful for testing and observing change.
  They are not calibrated ppm values.
*/

const int PIN_CO  = 1;
const int PIN_NH3 = 0;
const int PIN_NO2 = 4;

void setup() {
  Serial.begin(115200);
  delay(1000);

  analogReadResolution(12);

  Serial.println();
  Serial.println("====================================");
  Serial.println("MICS-6814 Gas Sensor Basic Test");
  Serial.println("ESP32-C3 Mini");
  Serial.println("CO   -> GPIO1");
  Serial.println("NH3  -> GPIO0");
  Serial.println("NO2  -> GPIO4");
  Serial.println("====================================");
}

void loop() {
  int coValue  = analogRead(PIN_CO);
  int nh3Value = analogRead(PIN_NH3);
  int no2Value = analogRead(PIN_NO2);

  Serial.print("CO: ");
  Serial.print(coValue);
  Serial.print(" | NH3: ");
  Serial.print(nh3Value);
  Serial.print(" | NO2: ");
  Serial.println(no2Value);

  delay(1000);
}
