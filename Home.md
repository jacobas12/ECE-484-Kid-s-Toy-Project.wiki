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

Amazon DIY Arduino car kit: 

An Arduino Uno and a Relay Shield were used as onboard control of the RC car. A 6 AA battery pack was used to power the car and it's components. The arduino receives signals from a transceiver, processes the information, and controls the wheels of the car based on that information. The relay shield is mounted on top of the arduino. It is used to protect the Arduino from the amount of power from the onboard battery power, as well as provide easier pin connections and common grounding to the circuitry. 

A second arduino was used and had a joystick and transceiver. This was the user control circuitry. The joystick uses two potentiometers to determine the position of the joystick in both the x and y directions. This is then sent to the arduino for processing. The transceiver is used to relay control information from the user arduino to the onboar arduino. The datasheet for the joystick and the transceivers are below. 

Joystick datasheet: https://components101.com/modules/joystick-module

Transceiver datasheet: https://www.sparkfun.com/datasheets/Components/SMD/nRF24L01Pluss_Preliminary_Product_Specification_v1_0.pdf
