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
The [Raspberry Pi 4 Model B](https://www.raspberrypi.com/products/raspberry-pi-4-model-b/) will be used for this project.  
It will be provided by my work place.    
The distance sensor used is [ToF1020](https://www.mikrocontroller.net/attachment/618619/TOF10120___-1.pdf) which RasPi will access via it's I2C port.  

# Open Source Projects Used
* [i2c-tools](https://github.com/mozilla-b2g/i2c-tools)
* [alsa-lib](https://www.alsa-project.org/files/pub/lib)
* [alsa-utils](https://www.alsa-project.org/files/pub/utils)

# Previously Discussed Content
The aesdchar kernel driver will be the basis of the ToF1020 driver.  
The ToF1020 driver will only implement the read function to return the distance value to the user.  

# New Content
ToF1020 driver will use other kernel modules to access I2C.  
On Advanced Embedded Linux development we've leared how to call kernel modules from user space application.  
On this final project ToF1020 driver will call i2c_get_adapter, i2c_transfer and i2c_put_adapter.  

# Shared Material
The [buildroot-assignments-base](https://github.com/cu-ecen-aeld/buildroot-assignments-base) repo will be used as the base line for this project.  

# Source Code Organization
Buildroot will be hosted at [final-project-wlbe4](https://github.com/cu-ecen-aeld/final-project-wlbe4)  
Theramin application code will be hosted on [raspi-theramin](https://github.com/wlbe4/raspi-theramin)

## Team project members:
* Lior Weintraub - Product manager and a Developer

# Schedule Page
[AESD Final Project](https://github.com/users/wlbe4/projects/1)