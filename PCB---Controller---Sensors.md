The Controller is a ATMEGA32 Controller embedded into a self designed PCB.
The PCB design was done with Fritzing. Fritzing is an easy to use PCB design program that provides most of the Standard electronic components and allows quick design of two layer PCBs. The board can be sent for manufacturing by Fritzing. (link see at bottom of page)

Features of the PCB:
- voltage Regulation (5 VDC, 3.3 VDC)
- two voltage circuits (Controller / servos)
- I2C Routing for IMU and Barometer
- I2C Level shift for 3.3 / 5VDC conversion
- servo headers
- GPS headers
- RS232 headers
- ISP Setup
- Pads for Controller reset

The PCB is designed to allow in System programming with a 6 Pin ISP programmer. The AVR ISP MKII is used within this Project. The programmer is automatically interfacing with the Atmel Studio IDE.

Basics on the understanding an the Setup of the Controller were found within the mikrocontroller.net Website. A tutorial on the first steps with the Controller gives a very good overview on the required Inputs to Setup the Controller (check links at bottom of page).

Sensors | Description | Interface
- Polulu 9DOF IMU | Accelerometer, Gyroscope, Magnetometer | I2C
- Sparkfun MPL115A1 | Barometric Pressure Sensor | I2C
- BYOD Airspeed Sensor | Barometric Airspeed Sensor | ADC
- NEO 6M GPS Receiver | GPS Receiver | NMEA Serial stream
- Sparkfun Open Log | Data Logger (Serial data on Micro SD Card logger) | Serial Data

Links
* http://fritzing.org
* http://www.mikrocontroller.net/articles/AVR-GCC-Tutorial
* https://www.pololu.com/product/1268
* https://www.sparkfun.com/products/9721
* http://www.buildyourowndrone.co.uk/air-speed-sensor-kit-mpxv7002dp.html
* https://www.sparkfun.com/products/9530
* http://www.hobbyking.com/hobbyking/store/__54795__NEO_6M_GPS_Module_US_Warehouse_.html
