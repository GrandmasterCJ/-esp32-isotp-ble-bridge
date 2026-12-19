# ISOTP BLE Bridge

This is a firmware rewrite which can bridge BLE to ISOTP. This can be installed on ESP32 with OBD2 modules which can interact with many german vehicle ECUs. (Bosch, Siemens)

Building and installing:
1) This project is built using the ESP32 native toolchain ESP-IDF (based on FreeRTOS) and can be compiled using `idf.py build`

Increases CAN TX packet timeout length from 250ms to 1s

# Supported software

2) VW_Flash, python based ecu flashing and logging software: <br>
https://github.com/bri3d/VW_Flash<br>

3) Some other J2534 software

# Supported hardware

1) Genuine Macchina A0 <br>
https://www.macchina.cc/catalog/a0-boards/a0-under-dash <br>

2) AMAleg - DIY Macchina A0 clone <br>
https://github.com/Switchleg1/AMAleg
