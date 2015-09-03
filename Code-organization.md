The µNav board is designed around a **dsPIC33FJ family** to both control the motors and perform navigation. The program is fully interrupt driven: after the initializations, the program enters in a "no-code" Main loop and every action is started via Interrupt Service Routines triggered by interrupts.

# Libraries reopositories
Routines are grouped in 3 satellites repositories:

## Kernel

* [or_kernel](https://github.com/officinerobotiche/or_kernel_c.X)
* [wiki](https://github.com/officinerobotiche/or_kernel_c.X/wiki)

In this kernel repositories are available all function to control all software task and all driver to control gpio in board and peripherals. 

## Common

* [or_common](https://github.com/officinerobotiche/or_common_c.X)
* [wiki](https://github.com/officinerobotiche/or_common_c.X/wiki)

In common are available all common function to analyze data or driver for I2C

## Communication bus

* [or_bus](https://github.com/officinerobotiche/or_bus_c.X)
* [wiki](https://github.com/officinerobotiche/or_bus_c.X/wiki)

In this repository is available all code to build a packet for serial communication.

# Folders Organization
Routines are grouped in four folders:

## Communication

Communication folder contains routines used for µNav communication with an external board used as Master board. Here are routines for UART and I2C communication.

## High control

Contains Odometry, Dead Reckoning routines and other high control routines.

## Motors

Contains PID function for motor and all peripherals configuration:

* PWM
* Input Capture
* QEI

## System

System folder contains Settings, Configuration word, Interrupt Service Routines.