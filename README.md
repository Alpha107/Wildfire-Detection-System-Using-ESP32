# Wildfire Detection System Using ESP32

An IoT-based system that detects early signs of forest fires using smoke and flame sensors and sends real-time alerts via GSM. This project demonstrates environmental monitoring and IoT integration.

---

## Introduction
The Wildfire Detection System is designed to detect fire hazards in forested or remote areas. Smoke and flame sensors continuously monitor the environment, and the ESP32 processes the sensor data. When a potential fire is detected, the system triggers visual (LEDs), audio (buzzers), and SMS alerts via a GSM module to notify authorities or users.

This project introduces IoT-based environmental monitoring and early warning systems. Early wildfire detection is critical in reducing forest damage, protecting wildlife, and preventing large-scale disasters.

---

## Components Used

| Component | Description | Purpose |
|-----------|------------|--------|
| ESP32 | Microcontroller with Wi-Fi & Bluetooth | Central controller |
| Smoke Sensors | MQ-2 / MQ-7 | Detect smoke or gas particles |
| Flame Sensors | Infrared sensors | Detect fire presence |
| LEDs | Indicator lights | Visual alert |
| Buzzers | Audio alerts | Audible warning |
| Resistors | Current limiting | Protect LEDs and circuits |
| RTC Module | DS3231 / DS1307 | Timestamp events |
| GSM Module | SIM800 / SIM900 | Sends SMS alerts |
| Jumper Wires | Electrical connections | Circuit wiring |

---

## System Diagrams

### Block Diagram
![Block Diagram](images/block_diagram.png)  
*Smoke and flame sensors monitor the environment. ESP32 processes data and triggers LEDs, buzzer, and GSM alerts when fire is detected.*

### Circuit Diagram
![Circuit Diagram](images/circuit_diagram.png)  
*Sensors are connected to ESP32 digital/analog pins. LEDs and buzzer are connected via resistors. RTC communicates via I2C, and GSM module via UART. Power is provided using batteries or regulated supply.*

---

## Problems Faced
- False alarms due to ambient smoke or sunlight  
- GSM module network issues causing delayed alerts  
- Sensor calibration challenges under varying environmental conditions  
- Power stability when multiple modules operate simultaneously  
- Ensuring accurate timestamping during power interruptions  

---

## Future Improvements
- Integrate Wi-Fi or LoRa for cloud-based monitoring  
- Deploy multiple sensor nodes for wider coverage  
- Implement solar-powered energy system for remote use  
- Use AI-based image detection for higher accuracy  
- Automate sprinklers or drones for immediate firefighting  
- Cloud data storage for historical fire analysis  

---

## Conclusion
The Wildfire Detection System using ESP32 provides a cost-effective solution for early fire detection. The project strengthened skills in IoT integration, sensor interfacing, and real-time alerting. Despite challenges with sensor calibration and network reliability, the system reliably detected simulated fires and sent alerts, making it a valuable prototype for environmental monitoring and disaster prevention.

---

## Images
*(Replace the placeholders with your actual images)*  
![Wildfire System Front](images/wildfire_front.png)  
![Wildfire System Top](images/wildfire_top.png)
