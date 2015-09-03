The µNav board is designed around a **dsPIC33FJ family** to both control the motors and perform navigation. The program is fully interrupt driven: after the initializations, the program enters in a "no-code" Main loop and every action is started via Interrupt Service Routines triggered by interrupts.

## Libraries reopositories
Routines are grouped in 3 folders:

* Communication
* Control
* System

## Folders Organization
Routines are grouped in 3 folders:

* Communication
* Control
* System

Communication folder contains routines used for µNav communication with an external board used as Master board. Here are routines for UART and I2C communication.

Control folder contains PID, Odometry and Dead Reckoning routines

System folder contains Settings, Configuration word, Interrupt Service Routines.