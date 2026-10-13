# Overview
This project streams live sensor data from a Remote Device Controller to a Command Station for visualization using MQTT.

The Remote Device Controller (RDC) will be implemented with a Raspberry Pi running embedded Linux.  Data is read from a sensor over I2C. The RDC acts as an MQTT client, publishing each reading to a broker. Remotely, a Command Station runs a separate broker which bridges to the RDC broker.  Readings are forwarded through the brokers to a data visualization frontend.

The key design parameter is to make the system modular so that any number and type of sensors, RDCs, Command Stations, and Data Frontends could be implemented in the future without significant changes to other parts of the system.

<img width="562" height="768" alt="image" src="https://github.com/user-attachments/assets/7a5096ed-a614-4312-a8f3-b487addd25d5" />

# Target Build System
Yocto

# Hardware Platform
* Remote Device Controller - Raspberry Pi 3 B+ ([Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).)
* Command Station - Personal Computer running Ubuntu 24.04
* Remote Sensor - HiLetgo SHT31-D Temperature and Humidity Sensor 

Hardware will be sourced by the development team.

# Open Source Projects Used
- [Eclipse Mosquitto](https://mosquitto.org/) - MQTT Broker and Client implementation
- [Foxglove Desktop App](https://app.foxglove.dev) and [Foxglove Python SDK](https://docs.foxglove.dev/docs/sdk?lang=python) - Command Station data visualization and data bridge
- [Python paho-mqtt](https://pypi.org/project/paho-mqtt/) - Command Station data bridge

# Previously Discussed Content
This project will leverage Yocto repository starter code hosted at [yocto-assignments-base](https://github.com/cu-ecen-5013/yocto-assignments-base.git) per [Build basic YOCTO image for RaspberryPi](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi)

# New Content
### Discussed in class:
* Userspace application development 
### Not Yet Discussed:
* Agile Scrum methodology
* [Enabling I2C on Raspberry Pi Yocto](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Enabling-I2C-on-Raspberry-Pi-Yocto)
* [MQTT Using Mosquitto on Yocto](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/MQTT-Using-Mosquitto-on-Yocto)
* [Build basic YOCTO image for RaspberryPi](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/Build-basic-YOCTO-image-for-RaspberryPi)
* [WiFi and ssh Configuration on RaspberryPi with Yocto Image](https://github.com/cu-ecen-aeld/yocto-assignments-base/wiki/WiFi-and-ssh-Configuration-on-RaspberryPi-with-Yocto-Image)

# Shared Material
This project will not leverage code from other coursework or using components from projects completed in previous semesters.

# Source Code Organization
* Yocto Repository will be hosted in this [repository](https://github.com/zokiobsi/aeld-final-project)
* Application code will be hosted in this [repository](https://github.com/zokiobsi/aeld-final-project-app)

# Team project members:
Joshua Roberson - Developer

# Schedule Page
[Modular telemetry stack with MQTT](https://github.com/users/zokiobsi/projects/1)

