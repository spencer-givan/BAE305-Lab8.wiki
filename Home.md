# BAE 305 Lab 8 - Transistors and Transistor Switches

# By: Spencer Givan and Ashley Bergman

# Summary
The purpose of this lab is to learn about the use of transistors as switches and current control devices. 

# Materials
* Breadboard
* Wires
* Transistors
* LEDs
* Switches
* Turning motor (Fan)
* Diodes
* 270 Ohm resistor, 1 kOhm resistor, and 2.2 Ohm resistor

# Assmembly Procedures

We assembled 5 circuits during this lab. The schematics are shown below. 

Circuit 1:

![circuit 1](https://user-images.githubusercontent.com/46691767/54958209-63ea5380-4f2b-11e9-8a00-a1b1f6913953.jpg)

Circuit 2:

![circuit 2](https://user-images.githubusercontent.com/46691767/54958221-6d73bb80-4f2b-11e9-9850-d013f3655ac8.jpg)

Circuit 3:

![circuit 3](https://user-images.githubusercontent.com/46691767/54958236-78c6e700-4f2b-11e9-93e9-95518a48cfb0.jpg)

Circuit 4: 

![circuit 4](https://user-images.githubusercontent.com/46691767/54958253-80868b80-4f2b-11e9-9889-0f45fe715c03.jpg)

Circuit 5: 

![circuit 5](https://user-images.githubusercontent.com/46691767/54958268-8bd9b700-4f2b-11e9-96ae-96f78cb63d80.jpg)


# Test Equipment
* Fluke DMM 
* Laptop with Arduino

# Test Procedures
For each circuit, we used the fluke to measure the voltages at each test point, the voltage across resistors, LEDs, switches, and motors. Then we calculated the currents through each of these components using Ohm's Law. 

For circuit 1, we were switching an LED directly connected to a switch. We took the voltage at all the test points while the switch was turned on and while the switch was turned off. 

For circuit 2, we were switching an LED connected through a transistor. We took the voltage at all the test points while the switch was turned on and while the switch was turned off.

For circuit 3, we were controlling LED current through a transistor. So we took the Voltages of when the LED was at its brightest and at its dimmest points. We also chose 4 midpoints between these bright and dim levels and took the voltage at these various points. 

For circuit 4, we were turning a motor on and off through a transistor. We took the voltage at all the test points while the switch was turned on and while the switch was turned off. 

For circuit 5, we were controlling a motor current and speed through a transistor. We took voltages of when the fan was at its fastest and slowest speeds. We also chose 4 midpoints between these fast and slow speeds and took the voltage at these various points.

For the last part of the lab we wrote an Arduino program to control the fan speed to follow states:
a.      Off: 10 seconds
b.	Ramp Up: 30 seconds
c.	Full Speed: 10 seconds
d.	Ramp Down: 30 seconds
e.	Repeat…

Our code is shown below:

![fan](https://user-images.githubusercontent.com/46691767/54965993-3a402500-4f49-11e9-8365-f8107349ec4a.jpg)

# Test Results
Circuit 1 Values: 

![Screen Shot 2019-03-25 at 10 01 45 PM](https://user-images.githubusercontent.com/46691767/54966174-d23e0e80-4f49-11e9-82d9-0e39bdadc4b5.jpg)

Circuit 2 Values: 

![circuit 2 values](https://user-images.githubusercontent.com/46691767/54969650-65c90c80-4f55-11e9-81fd-817bfe584c81.jpg)

Circuit 3 Values:

![circuit 3 values](https://user-images.githubusercontent.com/46691767/54969656-6bbeed80-4f55-11e9-8404-e03509902821.jpg)

Circuit 4 Values:

![circuit 4 values](https://user-images.githubusercontent.com/46691767/54969660-724d6500-4f55-11e9-8ce2-45517e8a1066.jpg)

Circuit 5 Values: 

![circuit 5 values](https://user-images.githubusercontent.com/46691767/54969662-78434600-4f55-11e9-9a3e-2bce63c98ccd.jpg)

# Discussion 
The resistor values used in our circuit are shown below: 

![Screen Shot 2019-03-25 at 10 01 35 PM](https://user-images.githubusercontent.com/46691767/54966151-c0f50200-4f49-11e9-84c0-93feb7cacfea.jpg)

Circuit 2:
1. How does the current through the button compare between circuits 1 and 2? There is more current through the button on circuit 2 than on circuit 1.
2. What is the voltage drop (VCE) across the transistor (Q1) when the LED is on? In this state, the transistor should be operating in the saturation region. The datasheet mentions a maximum voltage drop (VCE) of 1.2V. We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How does your measured VCE  compare to the ideal or the maximum listed in the datasheet? Our measured VCE is very similar to the ideal while the switch is on (0.21V).

Circuit 4:
1. What is the voltage drop (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED? VCE is 0.08 when the motor is on. This is quite a bit lower than the circuit that switched the LED.
2. How much current is going through the motor? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required? Around 2 A is going through the motor and this current is much larger than the current that the LED circuit used. A transistor would be required.

Other Discussion Questions: 
1. How does the gain and saturation voltage vary between the circuit configurations? The gain and saturation voltage is much larger on the circuit with the motor than the circuit with the LED.
