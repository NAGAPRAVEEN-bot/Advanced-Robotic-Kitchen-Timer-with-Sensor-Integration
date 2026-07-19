# Advanced Robotics Kitchen Timer (Sensor-Integrated)

An Arduino-based Robotic kitchen timer bot featuring tactile pre-set intervals and integrated ultrasonic sensor capabilities for real-time proximity detection.

 Core System Architecture
This project is built using a classic robotics **Sense-Think-Act** architecture loop to elevate it from a basic appliance into an intelligent, sensor-integrated safety device:

*   **Sense:** Active ultrasonic telemetry (HC-SR04) continuously scans the environment for spatial awareness and user proximity.
*   **Think:** An Arduino microcontroller runs embedded logic loops to process distance metrics and handle tactile input debouncing.
*   **Act:** The device triggers immediate real-time feedback via an LCD (16x2 I2C) interface and acoustic actuator alerts (piezo buzzer).

 Hardware Specifications
*   **Microcontroller:** Arduino Uno / Compatible MCU
*   **Sensors:** HC-SR04 Ultrasonic Distance Sensor
*   **User Interface:** Tactile Button Matrix (Pre-set UI optimization)
*   **Display:** 16x2 LCD with I2C module
*   **Actuators:** Piezo Buzzer
