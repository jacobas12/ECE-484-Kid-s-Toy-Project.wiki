**Welcome to the ECE-484-Kid-s-Toy-Project wiki!**
Allison Jacob

My project proposal is to create an RC car using my Arduino and a servo motors. This project uses servo motor libraries from Arduino to control the velocity and direction of each wheel of this 4-wheeled car. The wheels are controlled by a half-bridge driver, with each side of the car being operated by one half of the half-bridge. The car will be remotely controlled using RF transceiver modules. One transceiver will send one signal from a control arduino to the transceiver on the car arduino to control the directions of the wheels. The user will control the car using a joystick attachment for the arduino. This will allow control to go forward and backwards, as well as turn left and right relative to the car's forward position.

**Introduction**

This report will describe the design process and choices for this RC car. The following list will detail the content of this report.
* Initial Direction
* Components
* Design
* Code
* Improvements

**Initial Direction**

The initial direction of this report was to create an RC car with a speed monitoring system and display. The car was to use wheel encoders to determine velocity and an LCD screen on top of the chassis to display the speed. However, this was ultimately removed from the final project as the real-estate of the onboard Arduino of the car would not have nearly enough pins for these components. Instead, a joystick was implemented to provide complexity and control the car's movement. On top of that, two transceivers were used to relay the joystick control to the car. The following components section will briefly describe the functionality of all of the components of this project.

**Components**

The car frame, wheels, motors, and half-bridge driver were purchased from a DIY car kit on Amazon. The motors have two connections to them for power and ground. The half-bridge driver takes in four different control signals to operate the two sets of wheels. In this case, two wheels are connected to each half bridge, giving control of each side of the car. The link to the kit purchased can be seen below.

Amazon DIY Arduino car kit: https://www.amazon.com/dp/B01LYZDP9U?psc=1&ref=ppx_yo2ov_dt_b_product_details

An Arduino Uno and a Relay Shield were used as onboard control of the RC car. A 6 AA battery pack was used to power the car and it's components. The arduino receives signals from a transceiver, processes the information, and controls the wheels of the car based on that information. The relay shield is mounted on top of the arduino. It is used to protect the Arduino from the amount of power from the onboard battery power, as well as provide easier pin connections and common grounding to the circuitry. 

A second arduino was used and had a joystick and transceiver. This was the user control circuitry. The joystick uses two potentiometers to determine the position of the joystick in both the x and y directions. This is then sent to the arduino for processing. The transceiver is used to relay control information from the user arduino to the onboar arduino. The datasheet for the joystick and the transceivers are below. An image of the joystick and the transceivers are also below. 

Joystick datasheet: https://components101.com/modules/joystick-module

Transceiver datasheet: https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf

![image](https://github.com/jacobas12/ECE-484-Kid-s-Toy-Project/assets/123749995/7ad867e5-3dd9-4050-baa2-2763b0441ff9)


**Design**

The design of this project comes in two parts: the user control and the RC car. 

The user control takes input from an interactable joystick to determine the direction the robot would like to move. The joystick has the capability of moving the robot up, down, and turn left and right. The arduino reads the signal values of the joystick and sends the direct signals to the onboard transceiver. The joystick uses four pins: one power and ground pin, and two signal pins to indicate the x and y values of the joystick. The transceiver uses seven pins: one power and ground pin, two pins to create an RF radio object, and three pins to interpret the wireless signal data.

The onboard car has a battery pack, arduino and relay shield, a transceiver, four servo motors, and a half-bridge driver. The onboard transceiver receives signal data from the user control transceiver and sends the information to the arduino. The arduino then decides how the robot drives based on this signal and sends signals to the half-bridge driver. The half bridge then sends power to the specific wheels to drive. An image of the onboard RC car can be seen below.

![image](https://github.com/jacobas12/ECE-484-Kid-s-Toy-Project/assets/123749995/b11a2558-52cb-4fbd-a874-2e5895d7ed93)
![image](https://github.com/jacobas12/ECE-484-Kid-s-Toy-Project/assets/123749995/37e8cb3f-2ff0-4ffa-8c50-141649f5a1b1)

**Code**

There are three arduino code files in this project: Robot Drive, Transmitter, and Receiver. The robot drive is a reference for operating the servo motors of the car and half-bridge driver. It is not part of the final product of this project.

The Transmitter code initializes the transmitter and joystick for use. It then continues to loop and record the x and y values of the joystick. Those values are then sent through the transceiver. A serial monitor was used to determine the values sent. The joystick signals send digital values ranging from 0 and 660, and the receiver code uses this to control its drive algorithm. The sitting value of the joystick is around 340.

The receiver code initializes the servo motors and the transceiver. It continuously loops and takes in the received signal from the transceiver. It then interprets the data based on the values the joystick gave. If the x value is greater than 550, the code makes the robot drive forward. If the x values is less than 300, the car drives backward. The same thresholds are used for the y values, where greater than 550 turns right and less than 300 turns left. 

**Conclusion**

This robot car was a fun idea to develop and attempt. Unfortunately, due to unidentifiable problems with the transceiver communication, the robot was not able to receive signals from the control, and a demo was not able to be recorded. The joystick and servo motors operated well individually but due to pin spacing, a smaller demo with the two together could not be completed either. This is a major improvement that would need to be addressed in future iterations of this work. Another improvement to this idea would be to implement a velocity control for the car based on the joystick. Since the joystick uses a potentiometer, a range of velocities can be created that correspond to the joystick values, which can lead to greater control of the car. Lastly, a different method to communicate with the car or a method to save more pin space on the onboard vehicle would be beneficial to the success of the car.