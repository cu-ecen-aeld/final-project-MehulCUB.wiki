# Home Security System
## Project Definition:
Buildroot and Yocto are tools that can build a Linux image for various types of embedded systems. We will be developing a home security system that captures photos and measures temperature, humidity, and pressure within a room. Data will be transferred from client to server using the MQTT protocol.
 
## Goals and Motivation:
The motivation of the project is to implement client-server communication between two Raspberry Pi boards using MQTT and interface device drivers using both Buildroot and Yocto. One Raspberry Pi will integrate a camera module with some basic image processing functionality. The other Raspberry Pi will interface a Logitech webcam and the BME280 sensor for real-time data on ambient conditions. The end goal is for the user to be able to see captured images and data in a visualization that updates in real-time at a desired frequency.

## Block Diagram
![Block Diagram](https://github.com/cu-ecen-aeld/final-project-support-bjorn-mehul/blob/main/documentation/Final_Block_Diagram.png)

# Target Build System
We will use Buildroot as a target build system for the client board and Yocto as a target build system for the server board.

# Hardware Platform
* Raspberry Pi 3B
* Raspberry Pi 4
* BME280 sensor
* Raspberry Pi Camera Module V2
* Logitech C270 webcam

# Open Source Projects Used
* [Raspberry Pi platform documentation](https://www.raspberrypi.com/documentation/)
* [Paho MQTT Python library](https://www.eclipse.org/paho/index.php?page=clients/python/index.php)
* [BME280 Sensor Interfacing using C on linux](https://github.com/fm4dd/pi-bme280)

# Previously Discussed Content
* Buildroot setup scripts from Assignment 5
* Yocto setup scripts from Assignment 6

# New Content
* Camera drivers
* MQTT protocol for client-server communication
* Sensor Interfacing - Raspberry Pi using I2C driver implementation

# Shared Material
* Camera capture code from Professor Sam Siewert, RTES course.

# Source Code Organization
Three repositories will be used to host project code.

Buildroot repository for creating client image will be hosted [here](https://github.com/cu-ecen-aeld/final-project-bjornhnelson)

Yocto repository for creating server image will be hosted [here](https://github.com/cu-ecen-aeld/final-project-MehulCUB)

Source code and other shared test scripts will be hosted [here](https://github.com/cu-ecen-aeld/final-project-support-bjorn-mehul)

# Group Overview
The planned division of work between team members is described below, which is subject to change during development

## Team project members:
* Bjorn Nelson:
  * Buildroot setup for client Raspberry Pi
  * Camera driver and image processing for camera module v2
  * MQTT integration
  * Data visualization
* Mehul Patel:
  * Yocto setup for server Raspberry Pi
  * Camera driver and image processing for Logitech C270 webcam
  * BME280 sensor calibration and I2C interfacing
  * Data visualization

# Schedule Page
[Link to schedule](https://github.com/cu-ecen-aeld/final-project-bjornhnelson/wiki/Schedule-Page)