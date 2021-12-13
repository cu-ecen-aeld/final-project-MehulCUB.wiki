# Overview

This page provides an overview of Mehul's contribution to the AESD home security system final project

# Video Outline :
 See : https://drive.google.com/drive/folders/1RcmOH942X94AzbMPhFvFfMlWr88b5qwX

https://drive.google.com/file/d/1EyBGtVtEVEpuCREUXHwuwy1H8EMeuzgw/view?usp=sharing

 

The video demonstrates:
* Interfacing of I2C based BME280 Sensor on Yocto based Raspberry Pi 
* Camera Interfacing and Capturing images working on Yocto based Raspberry Pi  
* X11 GUI Support for Yocto based Raspberry Pi
* Display image in .ppm and .jpg format, image compression 
* MQTT communication between Server and Publisher Raspberry Pi
* Mehul's contributions to the project

## Challenges
My most difficult challenges when implementing this project were:

* Changes on GitHub to linux-firmware-rpidistro recipe within meta-raspberry layer temporarily broke our Yocto build midway through the project
* We had to hard-reset to the very initial stage and start developing the build script again
* For BME-280 Sensor interfacing - Linux implementation on C programming, calibration implementation was hard, and related libaray available online were outdated, and was not supported, which made sensor output still and values were not changing.  Calibration Code  Implementation worked properly on raspbian but did not work on Yocto because of dependencies branch was dead which had -lwiringpi library support was missing for yocto. It took a lot of time to figure out calibration implementation on it.
* Specifically, for the MQTT C package, I tried adding C by adding MQTT paho c library package, but the application code, to get it working was quite confusing as it had many dependency libraries. I tested MQTT message communication using C program it worked correctly. While working on C code for MQTT communication, I could not get relevant support for it, and got blocked for not finding the dependent package.  


## Lessons Learned
The most important topics I learned from this project were:
* How to build Yocto images flash them onto an SD card for specific hardware
* Adding x11, GUI, camera drivers, image compression tools, I2C, UART, SSH, wifi support in Yocto 
* Writing Build script step by step for custom image development 
* Got knowledge of different layers in Yocto and its requirement for specific hardware  
* Writing custom recipes for Yocto for adding different types of application packages
* How to implement camera capturing using  inbuilt V4l2 Linux driver 
* How to interface I2C based sensor, and how I can implement interfacing similar I2C based sensor on Linux (Yocto)
* How to implement MQTT data transfer using message broker and Paho MQTT Python library
* Most importantly, for Yocto It is best to learn python, as easy to get wide support for python based application development. 
