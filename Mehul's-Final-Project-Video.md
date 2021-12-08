# Overview

This page provide's an overview of Bjorn's contribution to the AESD home security system final project

# Video Outline
See https://youtu.be/qL7xUJa4x3U

The video demonstrates:
* MQTT communication between client and server
* Visualization of sensor data and captured images
* Bjorn's contributions to the project

## Challenges
My most difficult challenges when implementing this project were:

* Changes on GitHub to linux-firmware-rpidistro recipe within meta-raspberry layer temporarily broke our Yocto build midway through the project
* We had to hard-reset to the very initial stage and start developing the build script again
* For BME-280 Sensor interfacing - Linux implementation on C programming, calibration implementation was hard, and related libaray available online were outdated, and was not supported, which made sensor output still and values were not changing.  Code worked properly on raspbian but did not worked on Yocto because of dependencies. It took a lot of time to figure out.
* 


## Lessons Learned
The most important topics I learned from this project were:
* How to create Buildroot and Yocto images and flash them onto an SD card for specific hardware
* How to interface I2C based sensor can implement interfacing similar I2C based sensor on Linux (Yocto)
* How to implement MQTT data transfer using the mosquitto message broker and Paho MQTT Python library
* How to easily generate Yocto recipes for Python modules listed on pypi.org by using the pipoe command line tool
* How using an operating system like Raspbian can help speed up development when testing new features or peripherals
