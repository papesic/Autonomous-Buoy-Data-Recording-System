# Autonomous Buoy Data Recording System
**June 2024 version**
## Firmware (ESP32)

### Features
- Reads multiple sensors:
  - **SST (DS18B20 waterproof temperature)**
  - **AM2302 (air temperature + humidity)**
  - **MMA8451 accelerometer (motion/orientation)**
  - **MS5607 barometric pressure + temperature**
  - **GY-271 magnetometer (compass)**
  - **GPS (TinyGPS++)**
- Logs data to **SD card**.
- Transmits data packets via **LoRa**.


## System Architecture

1. **ESP32 buoy node**
   Reads sensors -> logs to SD -> transmits via LoRa
2. **LoRa reciever gateaway (e.g. Raspberry Pi)**
   Forwards recieved packets to an MQTT broker.
3. **Flask server**
   Subscribes to MQTT -> serves real-time dashboard via web browser
