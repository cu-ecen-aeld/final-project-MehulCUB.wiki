# Overview
## Home Security System Project Definition:
Buildroot and Yocto are tools that can build a Linux image for various types of embedded systems. We will be developing a home security system that captures photos and measures temperature, pressure, and humidity within a room. Data readings will be transferred from client to server, using either socket communication or the MQTT protocol.
 
## Goals and Motivation:
The goal of the project is to implement client-server communication for realtime BME280 sensor data between Raspberry Pi boards. Integration of a camera module with some basic image processing functionality (adjustments to contrast, exposure, saturation, etc.) will also be part of the overall system. The motivation of the project is to interface device drivers using both Buildroot and Yocto, as well as explore the tradeoffs between socket communication vs. the MQTT protocol.

## Block Diagram
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-MehulCUB/blob/master/Project_files/block_diagram.png)

# Target Build System
We will use Buildroot as a target build system for the server board and Yocto as a target build system for the client board.

# Hardware Platform
* Raspberry Pi 3B / 4
* BME280 sensor
* Raspberry Pi Camera Module V2 or Logitech Webcam (will test with both before selecting component)

# Open Source Projects Used
* [Raspberry Pi platform documentation](https://www.raspberrypi.com/documentation/)
* [MQTT messaging protocol](https://mqtt.org/)

# Previously Discussed Content
* Socket code from various assignments
* Buildroot setup scripts from Assignment 5
* Yocto setup scripts from Assignment 6

# New Content
* Camera driver
* Client - server code between Raspberry Pi boards
* MQTT protocol (alternative to socket programs)
* IPC - Interprocess communication - message queue
* Sensor Interfacing - Raspberry Pi using I2C Driver implementation

# Shared Material
* Nothing at this point, will update this section if changes occur

# Source Code Organization
Three repositories will be used to host project code.

Buildroot repository with associated server code will be hosted [here](https://github.com/cu-ecen-aeld/final-project-bjornhnelson)

Yocto repository with associated client code will be hosted [here](https://github.com/cu-ecen-aeld/final-project-MehulCUB)

Additional code will be hosted [here](https://github.com/cu-ecen-aeld/final-project-support-bjorn-mehul)

# Group Overview
The planned division of work between team members is described below, which is subject to change during the development

## Team project members:
* Bjorn Nelson:
  * Buildroot setup for server
  * Camera driver, image processing
  * client-server communication, MQTT integration
* Mehul Patel:
  * Yocto setup for client
  * BME280 sensor calibration, I2C/UART interfacing
  * client-server communication, MQTT integration

# Schedule Page
[Link to schedule](https://github.com/cu-ecen-aeld/final-project-MehulCUB/wiki/Schedule-Page)
