# Overview

This page provides an overview of Mehul's contribution to the AESD home security system final project

# Video Outline :
 See : https://drive.google.com/drive/folders/1RcmOH942X94AzbMPhFvFfMlWr88b5qwX

The video demonstrates:
* BME280 Sensor on Yocto based Raspberry Pi 
* Camera Capturing working on on Yocto based Raspberry Pi  
* Display image in .ppm and .jpg format, image compression 
* Mehul's contributions to the project

## Challenges
My most difficult challenges when implementing this project were:

* Changes on GitHub to linux-firmware-rpidistro recipe within meta-raspberry layer temporarily broke our Yocto build midway through the project
* We had to hard-reset to the very initial stage and start developing the build script again
* For BME-280 Sensor interfacing - Linux implementation on C programming, calibration implementation was hard, and related libaray available online were outdated, and was not supported, which made sensor output still and values were not changing.  Caibration Code  Implementation worked properly on raspbian but did not work on Yocto because of dependencies library was dead which had -lwiringpi library support was missing for yocto. It took a lot of time to figure out.


## Lessons Learned
The most important topics I learned from this project were:
* How to build Yocto image flash them onto an SD card for specific hardware
* Adding x11, camera driver, i2c, UART support in Yocto 
* writing Build script step by step for custom image development  
* How to implement camera capturing using  inbuilt V4l2 linux driver 
* How to interface I2C based sensor can implement interfacing similar I2C based sensor on Linux (Yocto)
* How to implement MQTT data transfer using the mosquitto message broker and Paho MQTT Python library
* How using an operating system like Raspbian can help speed up development when testing new features or peripherals
