The µNav board is designed around a **dsPIC33FJ family** to both control the motors and perform navigation. The program is fully interrupt driven: after the initializations, the program enters in a "no-code" Main loop and every action is started via Interrupt Service Routines triggered by interrupts.

All routines are grouped in four folders, the same names in *src* and *include* folders:

* **Communication** - Contains routines used for µNav communication with an external board used as Master board. Here are routines for UART and I2C communication;
* **High control** - Contains Odometry, Dead Reckoning routines and other high control routines;
* **Motors** - All control law and motor control configuration are defined in this folder;
* **System** - This folder contains Settings, Configuration word, Interrupt Service Routines.

For every folder we have three c files:

* **XXXX_init.c - XXXX_init.h** -- physical configuration peripherals;
* **XXXX_comm.c - XXXX_comm.h** -- communication messages associated for every type