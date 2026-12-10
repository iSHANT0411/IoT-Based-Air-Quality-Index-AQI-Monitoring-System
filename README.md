# IoT-Based-Air-Quality-Index-AQI-Monitoring-System
 Developed an IoT-based Air Quality Monitoring System to measure and monitor environmental parameters in real time. The system uses MQ135, PM2.5/PM10, and DHT22 sensors to collect air quality, particulate matter, temperature, and humidity data. ATmega328P and ESP32 are used for data processing, while LoRa (RYLR998) enables wireless communication between sensor nodes and the central monitoring unit. The collected data is displayed on an OLED, enabling real-time environmental monitoring.

## 1. Project Overview

The IoT-Based Air Quality Index (AQI) Monitoring System is designed to monitor environmental conditions and air pollution levels in real time. The system uses multiple sensors to collect air quality, particulate matter, temperature, and humidity readings.

The ATmega328P and ESP32 microcontrollers are used for sensor data acquisition and processing. LoRa (RYLR998) modules provide wireless communication between distributed sensor nodes and the central monitoring unit. The received sensor readings are displayed on an OLED display for real-time monitoring.

## 2. Objectives

- Monitor air quality and environmental parameters in real time.
- Measure particulate matter concentrations (PM2.5 and PM10).
- Monitor temperature and relative humidity.
- Enable wireless communication between sensor nodes.
- Display collected environmental data on an OLED.
- Develop a distributed and low-power IoT monitoring system.

## 3. Hardware Components

| Component | Purpose |
|---|---|
| ATmega328P | Sensor interfacing and data processing |
| ESP32 | Microcontroller-based data processing and system interfacing |
| MQ135 | Detects air-quality-related gases |
| DHT22 | Measures temperature and humidity |
| PM2.5 Sensor | Measures fine particulate matter concentration |
| PM10 Sensor | Measures particulate matter concentration |
| LoRa RYLR998 | Long-range wireless data communication |
| OLED Display | Displays collected sensor readings |
| Arduino IDE | Embedded programming and development |

## 4. System Architecture

The system follows a distributed sensor monitoring architecture consisting of sensor nodes and a central receiving unit.

**Sensor Node:**
- Sensors collect environmental parameters.
- The microcontroller reads the sensor outputs.
- Collected readings are processed and arranged into a data packet.
- The LoRa transmitter sends the packet wirelessly.

**Central Monitoring Node:**
- The LoRa receiver receives the transmitted packet.
- The receiving microcontroller processes the received information.
- The collected readings are displayed on the OLED.

## 5. Working Principle

The system operates through the following stages:

**Step 1: Data Acquisition**

The sensors continuously monitor environmental conditions.

- MQ135 detects air-quality-related gases.
- DHT22 measures temperature and humidity.
- PM2.5 and PM10 sensors measure particulate matter concentrations.

**Step 2: Sensor Interfacing**

The sensor outputs are interfaced with the microcontroller. Analog and digital signals are acquired according to the sensor interface.

**Step 3: Data Processing**

The microcontroller reads the sensor values, organizes the measurements, and prepares the information for wireless transmission.

**Step 4: Wireless Communication**

The RYLR998 LoRa module transmits the collected sensor information to the receiving node using LoRa wireless communication.

**Step 5: Data Reception**

The receiving LoRa module receives the transmitted information and forwards it to the connected microcontroller.

**Step 6: Data Display**

The receiving microcontroller processes the received readings and displays the environmental parameters on the OLED display.

## 6. Data Flow Architecture

The overall data flow is represented below:

```text
       ENVIRONMENT
            |
            v
     SENSOR ACQUISITION
            |
     +------+------+
     |      |      |
   MQ135  DHT22  PM2.5/PM10
     |      |      |
     +------+------+
            |
            v
    MICROCONTROLLER
    (ATmega328P / ESP32)
            |
            v
      DATA PROCESSING
            |
            v
     DATA PACKET CREATION
            |
            v
     LoRa TRANSMITTER
       (RYLR998)
            |
       WIRELESS LINK
       (LoRa RF)
            |
            v
      LoRa RECEIVER
       (RYLR998)
            |
            v
    RECEIVING MICROCONTROLLER
            |
            v
      DATA PROCESSING
            |
            v
       OLED DISPLAY
            |
            v
    REAL-TIME MONITORING
```

## 7. Communication Protocols and Technologies

The project uses different communication methods for sensor interfacing and wireless data transmission.

### A. LoRa Communication

LoRa (Long Range) is a low-power, long-range wireless communication technology based on Chirp Spread Spectrum (CSS) modulation.

In this project, RYLR998 modules are used to transmit environmental sensor readings between the sensor node and the receiving node.

**Key characteristics:**
- Long-range wireless communication.
- Low power consumption.
- Suitable for distributed IoT monitoring.
- Supports communication without requiring Wi-Fi or cellular connectivity between the LoRa nodes.

### B. UART (Universal Asynchronous Receiver-Transmitter)

UART is a serial communication protocol used by the microcontroller to communicate with the RYLR998 module.

The RYLR998 uses AT commands to configure the module and transmit data.

Example transmission command:

```text
AT+SEND=<Address>,<Length>,<Data>
```

Here:
- Address: Destination LoRa module address.
- Length: Number of bytes in the transmitted payload.
- Data: Actual sensor information.

### C. Sensor Communication

| Sensor | Interface |
|---|---|
| MQ135 | Analog output (ADC) |
| DHT22 | Single-wire digital communication |
| PM2.5/PM10 | Depends on the specific sensor model; commonly UART or other digital interfaces |

### D. OLED Communication

The OLED display can communicate with the microcontroller using I2C or SPI, depending on the display module and its wiring.

## 8. Data Format and Packet Structure

The sensor readings are organized into a structured data packet before wireless transmission.

An illustrative application-level payload could be:

```text
MQ135:125,PM2.5:35,PM10:62,
TEMP:29.5,HUM:65
```

**Data fields:**

| Parameter | Example | Description |
|---|---:|---|
| MQ135 | 125 | Sensor reading |
| PM2.5 | 35 | Fine particulate concentration (µg/m³) |
| PM10 | 62 | Particulate concentration (µg/m³) |
| TEMP | 29.5 | Temperature (°C) |
| HUM | 65 | Relative humidity (%) |

The RYLR998 transmits the application payload as data through its LoRa communication link. The receiving module delivers the payload to the receiving microcontroller.

*Note: The above payload is an illustrative format for documentation. The actual field names, order, separators, units, and encoding must match your implemented firmware.*

## 9. Software and Development Tools

| Technology | Application |
|---|---|
| Arduino IDE | Embedded software development |
| Embedded C/C++ | Microcontroller programming |
| UART | Serial communication with LoRa modules |
| ADC | Reading analog sensor signals |
| LoRa | Wireless communication |
| I2C/SPI | OLED interfacing, depending on hardware configuration |

## 10. Key Features

- Real-time environmental parameter monitoring.
- Multiple sensor integration.
- Wireless sensor data transmission using LoRa.
- Distributed sensor monitoring architecture.
- Microcontroller-based data acquisition and processing.
- OLED-based display of sensor readings.
- Low-power wireless communication capability.

## 11. Applications

- Smart city environmental monitoring.
- Industrial air pollution monitoring.
- Indoor air quality monitoring.
- Environmental research and analysis.
- Remote air quality monitoring stations.

## 12. Future Scope

- Cloud-based data storage and monitoring.
- Web-based dashboard for visualization.
- Historical data analysis and reporting.
- GPS-based sensor node location tracking.
- Automated alerts when pollution levels exceed configured thresholds.
- Improved sensor calibration and AQI calculation using applicable air quality standards.

## 13. Conclusion

The IoT-Based Air Quality Index Monitoring System provides a wireless approach to environmental monitoring by integrating multiple sensors, microcontrollers, and LoRa communication technology. The system enables the collection, wireless transmission, reception, and display of environmental parameters, providing a foundation for distributed air quality monitoring applications.
