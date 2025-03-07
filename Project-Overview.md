# Overview
The goal of this project is to build a new music instrument based on the idea of [The theremin](https://www.youtube.com/watch?v=-QgTF8p-284).  
This instrument will include a distance sensor that will have it's reading translated into [MIDI](https://computermusicresource.com/MIDI.Commands.html) commands.  
The motivation is to expose kids to the wonders of music creation and allow them to generate sounds based on thier hand movements.
```mermaid
graph TD;
    A[ToF1020 Distance Sensor] -->|I2C| B[Raspberry Pi];
    B -->|USB| C[Digital Piano];
    
    subgraph "Music Instrument System"
        A
        B
        C
    end
```

# Target Build System
The target build system for this project will be [buildroot](https://buildroot.org/)

# Hardware Platform
The [Raspberry Pi 3 Model B](https://www.raspberrypi.com/products/raspberry-pi-3-model-b/) will be used for this project.  
The distance sensor used is [ToF1020](https://www.mikrocontroller.net/attachment/618619/TOF10120___-1.pdf) which RasPi will access via it's I2C port.  

# Open Source Projects Used
* [WiringPi](https://github.com/WiringPi/WiringPi)
* [i2c-tools](https://github.com/mozilla-b2g/i2c-tools)
* [libasound2](https://github.com/pop-os/libasound2)

# Previously Discussed Content
The aesdchar kernel driver will be the basis of the ToF1020 driver.  
The ToF1020 driver will only implement the read function to return the distance value to the user.  

# New Content
ToF1020 driver will use devicetree overlay to be added into the RaspPi.  
The following YouTube video [Device Tree driver for an I2C Device](https://www.youtube.com/watch?v=GQ1XwFWA2Nw) will be used as a reference.  
Learning about device trees and working with device tree overlays are very important topics in Advanced Embedded Linux development.  

# Shared Material
The [buildroot-assignments-base](https://github.com/cu-ecen-aeld/buildroot-assignments-base) repo will be used as the base line for this project.  

# Source Code Organization
Buildroot will be hosted at [final-project-wlbe4](https://github.com/cu-ecen-aeld/final-project-wlbe4)  
Theramin application code will be hosted on [raspi-theramin](https://github.com/wlbe4/raspi-theramin)

## Team project members:
* Lior Weintraub - Product manager and a Developer

# Schedule Page
[AESD Final Project](https://github.com/users/wlbe4/projects/1)