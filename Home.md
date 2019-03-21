# Lab 8 - Transistors and Transistor Switches

# By: Whitney Phelps, Cameron Magolan, & Katie Ricciardi

# Summary
The purpose of this lab is to learn how to use transistors as switches and current control devices. This is done by building five different circuits, a normal switch-LED, a transistor switch-LED, a current control transistor-LED, a transistor switch-motor, and a current control transistor-motor. For the first circuit, we switched an LED on and off directly connected to a switch and measured the different voltages. For the second circuit, we switched an LED on and off directly connected to a transistor and measures the different voltages. For the third circuit, we switched an LED on and off through a transistor and measured the different voltages at different LED brightness levels. For the fourth circuit, we turned a motor on and off through a transistor and measured the different voltages. For the fifth circuit, we controlled a motor's current and speed through a transistor and measured the different voltages for the different fan speeds. Finally, we wrote Arduino code that controlled the fan speed to turn off, ramp up, stay on at full speed, and then ramp down. 

Due to unclear language in the original lab report, our group performed all of the below tests with the power supply off where we were required to check voltages for "Circuit off". Because of this discrepancy, our results are likely slightly off from the desired results. Consequently, we found the transistors to have a larger voltage drop across them than the datasheet's 1.2V listed value. We also found a very low gain value for circuit 5 while circuit 3 had gain values more closely associated with actual values. 

# Materials  
* Resistors:  
  * 270 Ohm
  * 1 kOhm
  * 2.2 kOhm
* Breadboard  
* 1k Potentiometer  
* Wires
* Green LED  
* JE125 Diode
* Pinned Button  
* TIP 31C Transistor 
* DC 0.17A NMB-MAT Minebea Motor, Model FBA08A12M
* Power Supply 

# Assembly Procedures

Attach the power supply to the breadboard and set it to 5V.
 
## Circuit 1 - Normal Switch-LED  
1. Wire from the power rail to the 270 resistor.
2. In series, place the green LED.
3. In series, place the button switch.
4. Wire the other end of the button switch to the ground rail.

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Circuit%201.png" align="center" height="350"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/IMG_5868.JPG" align="center" height="400"  ></a>

## Circuit 2 - Transistor Switch-LED
1. Wire from the power rail, to the 270 ohm resistor.
2. In series, place the green LED.
3. In series, place pin 2 of the transistor to the LED.
4. Wire pin 3 of the transistor to ground. 
5. Wire pin 1 of the transistor to the 1k ohm resistor. 
6. In series, place the button switch connected to the 1k ohm resistor. 
7. Connect the other pin of the button switch to the power rail. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Circuit%202.png" align="center" height="400"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/IMG_5869.JPG" align="center" height="400"  ></a>

## Circuit 3 - Current Control Transistor-LED
1. Wire from the power rail, to the 270 ohm resistor.
2. In series, place the green LED.
3. In series, place pin 2 of the transistor to the LED.
4. Wire pin 3 of the transistor to ground. 
5. Wire pin 1 of the transistor to the 1k ohm resistor. 
6. In series, place the 1k ohm potentiometer connected to the middle pin of the 1k ohm resistor. 
7. Connect the third pin of the potentiometer to ground and the first pin to the power rail. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Circuit%203.png" align="center" height="400"  ></a>


## Circuit 4 - Transistor Switch-Motor
1. Wire from the power rail, to the 2.2 ohm resistor.
2. Place the fan and the diode in parallel connected to the 2.2 ohm resistor with the diode not allowing current through (See schematic below).
3. Connect the fan and diode circuit to pin 2 of the transistor.
4. Wire pin 3 of the transistor to ground. 
5. Wire pin 1 of the transistor to the 1k ohm resistor. 
6. In series, place the button switch connected to the 1k ohm resistor. 
7. Connect the other pin of the button switch to the power rail. 
  

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Circuit%204.png" align="center" height="400"  ></a>

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/IMG_5871.JPG" align="center" height="400"  ></a>

## Circuit 5 - Current Control Transistor-LED
1. Wire from the power rail, to the 2.2 ohm resistor.
2. Place the fan and the diode in parallel connected to the 2.2 ohm resistor with the diode not allowing current through (See schematic below).
3. Connect the fan and diode circuit to pin 2 of the transistor.
4. Wire pin 3 of the transistor to ground. 
5. Wire pin 1 of the transistor to the 1k ohm resistor. 
6. In series, place the 1k ohm potentiometer connected to the middle pin of the 1k ohm resistor. 
7. Connect the third pin of the potentiometer to ground and the first pin to the power rail. 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Circuit%205.png" align="center" height="400"  ></a>

## Circuit 5 Part 2- Current Control Transistor-LED
8. Write this code to control the fan speed:
- Off 10 seconds
- Ramp up 30 seconds
- Full speed 10 seconds
- Ramp down 30 seconds
- Repeat
9. Replace the potentiometer with the Arduino connecting the PWM pin to point T6.  

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Screen%20Shot%202019-03-07%20at%204.56.28%20PM.png" align="center" height="400"  ></a>


# Test Equipment
* Fluke 87V True RMS Multimeter
* Global Specialties Model 1301A Power Supply (Station 1)
* SparkFun RedBoard - Programmed with Arduino & computer cord

# Test Procedures
**Measure and record all actual resistor values and the voltage output of the power supply to use in calculations.**

## Circuit 1, 2, & 4 
Using the schematics above, measure the voltage at each nodal point (T1, T2, etc.) and record in the 'Test Point' part of the table. Once each point has been measured, use the nodes to calculate the voltage drop across the listed 'Components' in the middle of the table. _Example Circuit 1: Component R1 Voltage Across (Circuit on) =  T1 - T2 = 4.962V - 4.961V = 0.001V._ 

Finally,  Calculate the current through the the listed components by using Ohm's law. _Example Circuit 1: Current through (Circuit on) D1 = R1 voltage / R1 resistance = 0.001V/267.8ohms = 3.73e-6A._ 

**Reminder: Current in series is constant. Voltage is measured by placing the multimeter in parallel with the circuit element.**


## Circuits 3 & 5 
Circuit 3 requires taking measurements across the various nodal points with the LED on full brightness, super dim, and four points in between. Adjust the potentiometer to get the in-between points. 

Circuit 5 requires taking measurements across the various nodal points with the fan on full speed, super slow, and four points in between. Adjust the potentiometer to get the in-between points. Follow the below procedure to take the measurements (same as with circuits 1, 2, & 4).

Using the schematics above, measure the voltage at each nodal point (T1, T2, etc.) and record in the 'Test Point' part of the table. Once each point has been measured, use the nodes to calculate the voltage drop across the listed 'Components' in the middle of the table. 
Finally,  Calculate the current through the the listed components by using Ohm's law.







# Test Results
## Circuit 1  
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Screen%20Shot%202019-03-07%20at%204.14.54%20PM.png" align="center" height="400"  ></a>
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Screen%20Shot%202019-03-07%20at%204.17.12%20PM.png" align="center" height="200"  ></a>  
  
## Circuit 2  
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Screen%20Shot%202019-03-07%20at%204.19.18%20PM.png" align="center" height="500"  ></a>  

## Circuit 3  
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Screen%20Shot%202019-03-07%20at%204.21.32%20PM.png" align="center" height="500"  ></a>    
  
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/c3.PNG" align="center" height="350"  ></a> 

## Circuit 4  
<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/Screen%20Shot%202019-03-07%20at%204.25.48%20PM.png" align="center" height="500"  ></a> 
  
## Circuit 5  

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/results%205.PNG" align="center" height="500"  ></a> 

<a href="url"><img src="https://github.com/clma259/BAE305_sp19_Lab8/blob/master/c5.PNG" align="center" height="350"  ></a> 

# Discussion


## Circuit 2: 
How does the current through the button compare between circuits 1 and 2?  

* The current through the button in circuit 1 measured was determined by the aforementioned equation outlined under the Test Procedures as 3.73E-06 Amperes, and the current through the button in current 2 was calculated as 1.01E-03 Amperes. 

What is the voltage drop (VCE) across the transistor (Q1) when the LED is on? In this state, the transistor should be operating in the saturation region. The datasheet mentions a maximum voltage drop (VCE) of 1.2V. We would actually like a much smaller value, such as the fraction of a volt that you measure across the switch, S1, when it is pressed. How does your measured VCE  compare to the ideal or the maximum listed in the datasheet?  
  
* The voltage drop across the transistor when the LED is on is 3.44 Volts. As the maximum listed voltage drop in the datasheet is supposed to be 1.2V, we can see that our measured voltage is not ideal and is much higher than the listed value. 

## Circuit 4:
What is the voltage drop (VCE) across the transistor (Q1) when the motor is on? How does this compare with the circuit that switched the LED?  

* The voltage drop across the transistor when the motor is on is 4.141V. In circuit 2 we saw a voltage drop of 3.44V which indicates that the motor has more resistance than the LED light that affects the transistor. 

How much current is going through the motor? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?  
  
* The current through the motor was calculated to be 5.65E0-02 Amperes. The LED circuit had a current of 1.01E-03 Amperes which shows that it could not support the motor directly and would need the transistor switch in the circuit to allow more power to the motor. 

## Overall:

How does the gain and saturation voltage vary between the circuit configurations?  

* In all of the circuits in this lab, we found our saturation voltage to be quite high, and our gain to be low in circuit 5 and high in circuit 3. 

### Disclaimer: 

Due to unclear language in the lab instructions, our group performed all of our tests without "turning on" the circuit by activating the transistor; we simply turned the DC Power Supply on and off to obtain the needed data. When we brought this discrepancy to the attention of the professor, we were instructed to complete the lab using the current method for consistency purposes. 
