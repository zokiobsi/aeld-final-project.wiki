# Overview
This project streams live sensor data from a Remote Device Controller to a Command Station for visualization using MQTT.

The Remote Device Controller (RDC) will be implemented with a Raspberry Pi running embedded Linux.  Data is read from a sensor over I2C. The RDC acts as an MQTT client, publishing each reading to a broker. Remotely, a Command Station runs a separate broker which bridges to the RDC broker.  Readings are forwarded through the brokers to a data visualization frontend.

The key design choice is to make the system modular so that any number and type of sensors, RDCs, Command Stations, and Data Frontends could be implemented in the future without other parts of the system needing to change.
<img width="492" height="685" alt="image" src="https://github.com/user-attachments/assets/4f3c49a1-af46-4fad-b888-9124831c023a" />

# Target Build System
Yocto

# Hardware Platform
Raspberry Pi 3 B+
[Supported Hardware](https://github.com/cu-ecen-aeld/aesd-assignments/wiki/Supported-Hardware-Platforms).

Hardware will be sourced by the development team.

# Open Source Projects Used
TBD: Mention any open source project content you intend to use with the project, beyond the base platform buildroot/yocto packages already used in assignments.

# Previously Discussed Content
TBD: Mention any content covered in previous assignments, lectures, or book sections you plan to use with the project as a basis. For instance, if you plan to use the aesdsocket or aesdchar componets either partially or completely.

# New Content
TBD: Mention the new content you plan to cover with your assignment, separating between items we've discussed in class already but not included in previous assignments and items we have not yet discussed in class.

# Shared Material
TBD: Detail any portion of the project leveraged from other coursework or using [components from previous semesters](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki) by yourself or others.

# Source Code Organization
TBD: Modify the content below:
Buildroot or Yocto Repository will be hosted at [TBD]
ApplicationX code will be hosted in in a repository at [TBD]
We request X additional repositories for application Y and Z.

# Team project members:
TBD: list members. List high level role in the project for each member

# Schedule Page
TBD: Include link to shared schedule wiki page below.

