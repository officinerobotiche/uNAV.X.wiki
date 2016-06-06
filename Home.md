# Welcome to the uNAV.X wiki!

The uNav is a little powerful motor control board in 4x4cm and is open source and open hardware project is fully available on github. With this board you can control two DC brushed motors with different control law, position control, velocity control and torque control. The board works better with ROS.

![unav](http://i1.wp.com/rnext.it/wp-content/uploads/2012/11/unav.png?w=226)

#Firmware
inside the unav beats an "home made" kernel that control all peripherals and with these can control two DC brushed motors. All code as written in MPLABX.
* [uNAV](https://github.com/officinerobotiche/uNAV.X) - The main repository with the motor controller, interaction system

***

* [OR_BUS_C](https://github.com/officinerobotiche/or_bus_c.X) - With this library the unav can communicate with a PC or another board with same protocol. In OR_BUS are collected all type of messages can send or receive.
* [OR_KERNEL_C](https://github.com/officinerobotiche/or_kernel_c.X) - The heartbeats of the unav is written inside in this library. In this library are collected the system and task manager, the controller for the I2C, gpio, etc etc
* [OR_COMMON_C](https://github.com/officinerobotiche/or_common_c.X) - In this library are written the driver for eeprom, lcd, and other general math function.

#Team
This project is open source and open hardware, but the main team is composed by:

Team | Role
-----|------
[Raffaello Bonghi](http://rnext.it/raffaello-bonghi/) | develop firmware, develop ros library, documentation
Mauro Soligo | develop hardware and electronics
[Walter Lucetti](http://www.robot-home.it/blog/en/chi-e-myzhar/) |develop human interface
Marco Fabbri | documentation