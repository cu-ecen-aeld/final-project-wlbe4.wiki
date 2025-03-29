# Lior Weintraub's Final Project Video

## Overview
This page provides an overview of Lior Weintraub's AESD Final Project

## Video Outline
See [Final Project - The Theramin](https://youtu.be/BKVLrbM14QA)  
The video demonstrates and shows the implementation on the final project.  
The core of this project is a Raspberry Pi running embedded Linux.  
The Raspi is connected to a ToF1020 time-of-flight distance sensor over I2C bus.  
The distance values read from the sensor 20 times per second and the values   
read are converted into MIDI notes played on a Digital Piano.  

## Challenges
My most difficult challenge when implementing this project were:
* Calling other drivers from my driver (as opposed to using IOCTL from user space)
* Converting \ Scaling the distance into MIDI notes.
* Working with the ALSA library (modprobe snd-usb-audio)
* Enabling  I2C bus on Raspberry Pi (modprobe i2c-bcm2835 and modprobe i2c-dev)

## Lessons Learned
* Project management
* Agile and Scrum
* Working with git issues
