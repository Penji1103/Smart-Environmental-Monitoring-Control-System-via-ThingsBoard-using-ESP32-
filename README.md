# Smart-Environmental-Monitoring-Control-System-via-ThingsBoard-using-ESP32-
ESP32-based system for monitoring environmental parameters on ThingsBoard, including automatic power-switching to reduce dependency.


The system consists of two microcontrollers: an ESP32 and an Arduino Nano.

The ESP32 serves as the main microcontroller, responsible for reading sensor data and transmitting it to ThingsBoard. The Arduino Nano is used for command input and configuring environmental threshold parameters.

The sensors used in this project include:

* **DHT11**: Measures temperature and humidity.
* **BH1750**: Measures light intensity.
* **Microphone with an amplifier module**: Measures sound intensity (noise level).
* **Sharp GP2Y1010AU0F**: Measures fine dust (particulate matter) concentration.
