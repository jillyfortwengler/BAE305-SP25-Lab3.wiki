Welcome to the BAE305-SP25-Lab3 wiki!
# Lab 3 - Let's Switch: Transistors as Switches
Jillian Fortwengler and Lauren Kargas

2/17/2025
## Introduction
This lab is about understanding diodes and transistors. To utilize the simplicity of the bipolar junction transistor (BJT) they are used as a switch/current control in the lab. To understand how the BJT works it will put in different operating modes while controlling the current through an LED and a motor. 

## Methods
### Instruments and Components
* A Digital Multimeter
* A DC Power supply
* Resistors: 2.2Ω, 270Ω, 1kΩ
* An LED (any type)
* A sliding switch (we used a wire that modeled the switch)
* An electric motor
* A NTE 125 diode
* A 1kΩ trimmer potentiometer
* A TIP31C transistor

### Part 1 - LED Driving Circuits
First, the resistor values need to be measured and verified to match the color labels with the Digital Multimeter (DMM). This is recorded in Table 1. Next, a circuit needs to be made to resemble the schematic in Figure 3. Test and record the voltage at each test point (T1, T2, etc.) and put into Table 2. During this procedure ensure the voltages are measured with respect to ground at test point 4. When testing, T1 should equate to the input voltage, 5 Volts. For each test point, the voltage needs to be measured when the switch is on and also when the switch is off. Currents were calculated by using Ohm's Law and all recorded into Table 2.

![image](https://github.com/user-attachments/assets/84166951-ab22-4fd0-b38e-9cfbbb24886b)

![image](https://github.com/user-attachments/assets/8ac1fa40-2ff9-4c1e-b0a7-145004ea5da1)

![image](https://github.com/user-attachments/assets/bf0e78f6-86d3-4528-9fc4-9775076ba5a5)

The next circuit circuit built is shown in Figure 4 schematic. Test point 7 is connected to the 5VDC output and values were recorded in Table 3. Voltage can be measured with the Digital Multimeter(DMM) positive terminal on the test point and the negative terminal on ground, test point 4. The voltages need to be measured while the switch is on and while the switch is off to make note of differences. The current must then be calculated using Ohm's Law. Test points 5 and 7 should be 5 Volts. 

![image](https://github.com/user-attachments/assets/c33b39fb-fbeb-4162-8f1b-897b6e854621)

![image](https://github.com/user-attachments/assets/d23d0a48-b279-460b-951e-b0de70e9039f)



The next circuit was built following the Figure 5 schematic. Following the same procedures as the previous circuits, you will measure the voltage at each test point four times: Dim LED, Midpoint 1, Midpoint 2, and Bright LED. To do this, test the brightness of the LED by changing the resistance in the potentiometer so the range of the LED is known. Record voltage when the LED is barely visible as the dim LED mark and its full brightness at bright LED mark. Record the found values in Table 4. 

![image](https://github.com/user-attachments/assets/2e5ba85d-5933-41bd-8b37-86fb5bb26789)

![image](https://github.com/user-attachments/assets/450bf795-68ea-41ec-91ad-e67c09c1c3d4)

Finally, create a table and a grab showing the IB, IC, and VCE at various input voltages. Graph this table for the various input voltages.


### Part 2 - Motor Driving Circuit

First, build a circuit following the Figure 6 schematic. Measure all voltages at each test point four times. Once for slow motor, midpoint 1, midpoint 2, and fast motor. You can test the range of the potentiometer at different resistances before determining the midpoints. The speed of the motor is related to the current, increased current speeds the motor up. The voltages and currents are recorded in Table 5. 

![image](https://github.com/user-attachments/assets/4f448dc3-a10a-457a-9dcf-0aa2e1ef21f2)

![image](https://github.com/user-attachments/assets/0fb173d5-dfda-4b11-9254-e91579d4e025)

Finally, create a table and a grab showing the motor's current, the resistor's current, and the gain (motor current divided by resistor current). Graph this table for the various input voltages.

## Results
### Circuits

![Circuit 1](![IMG_1848](https://github.com/user-attachments/assets/600b43de-2c57-4a3b-b7a6-ac3b95c4e888) _Circuit 2_ ![IMG_1851](https://github.com/user-attachments/assets/54d1883b-8994-49ce-a22b-312a03d52ba8) _Circuit 3_ ![IMG_1852](https://github.com/user-attachments/assets/d4789885-be2f-4acd-8b6a-7e162d8f863a))

![IMG_1848](https://github.com/user-attachments/assets/600b43de-2c57-4a3b-b7a6-ac3b95c4e888)


![IMG_1851](https://github.com/user-attachments/assets/54d1883b-8994-49ce-a22b-312a03d52ba8)


![IMG_1852](https://github.com/user-attachments/assets/d4789885-be2f-4acd-8b6a-7e162d8f863a)


### Tables

_Table 1: Real values of the resistors_
| Resistor (nominal value) | Actual value (ohms) |
|--------------------------|---------------------|
|            270           |         268.2       |
|            1k            |         0.984       |
|            2.2           |         2.3         |

_Table 2: Circuit 1: Measurements in a Circuit with an LED directly connected to a switch_
| Test Point | Voltage (Switch on) | Voltage (Switch off) | 
|------------|---------------------|----------------------|
|     T2     |         1.87        |           5          |
|    T3   |         0.012 | 3.68| 
|-|-|-|
| Component | Voltage across (Switch on) | Voltage across (Switch off) |
| R1 | 2.76 | 0 |
| LED1 | 1.85 | 0.37 |
| S1 | 0.008 | 0 |
|-|-|-|
| | Current through (Switch on) | Current through (Switch off) | 
| LED1 | 11.5 | 0 | 

_Table 3: Circuit 2: Measurements on a circuit with an LED connected through a transistor_
| Test Point | Voltage (Switch on) | Voltage (Switch off) | 
|------------|---------------------|----------------------|
|T2|1.9|5.01|
|T3 (_Vce_)| 0.03 | 3.69| 
|T5 (_Vbe_)|0.71|0.007|
|T6| 5 | 0.007| 
|-|-|-|
| Component | Voltage across (Switch on) | Voltage across (Switch off) |
| R1 | 3.1 | 0 |
| LED1 | 1.86 | 0.35 |
| R2 | 4.3 | 0 |
| S1 | 4.3 | 0 |
|-|-|-|
| | Current through (Switch on) | Current through (Switch off) | 
| LED1 (_Ic_) | 0.013 = 13mA | 0.001 | 
| R2 (_Ib_) | 0.006 = 6mA | 0 | 

_Table 4: Circuit 3: Controlling LED current using a transistor_
| Test Point | Voltage (Dim LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
|-|-|-|-|-|
|T2|4.424|3.8|2.1|2|
|T3 (_Vce_)| 2.56|1.93|0.15|0.05|
|T5 (_Vbe_)| 0.558|0.57|0.6|0.6|
|T6| 0.566|0.59|0.66|0.937|
|-|-|-|-|-|
| Component | Voltage across (Dim LED) | Voltage across (Midpoint 1) | Voltage across (Midpoint 2) | Voltage across (Bright LED) |
| R1 |0.58|1.2|2.9|3|
| LED1 |1.864|1.87|1.95|1.95|
| R2 | 0.002|0.02|0.06|0.337|
|-|-|-|-|-|
| | Current through (Dim LED) | Current through (Midpoint 1) | Current through (Midpoint 2) | Current through (Bright LED) | 
| LED1 (_Ic_) |  2.25mA|10.7mA|10.9mA|11.1mA|
| R2 (_Ib_) |0.01mA|0.37mA|0.67mA|3.37mA|
| Gain (_Ic_/_Ib_) | 225|28.91|16.26|3|

_Table 5: Circuit 4: Controlling motor current and speed using a transistor_
| Test Point | Voltage (Slow Motor) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Fast motor) | 
|-|-|-|-|-|
|T2|4.85|4.81|4.8|4.8|
|T3 (_Vce_)|2.89|0.85|0.46|0.114|
|T5 (_Vbe_)|0.651|0.661|0.67|0.7|
|T6|0.835|0.9|0.95|1.5|
|-|-|-|-|-|
| Component | Voltage across (Slow motor) | Voltage across (Midpoint 1) | Voltage across (Midpoint 2) | Voltage across (Fast Motor) |
| R1 | | | | |
| LED1 | | | | |
| R2 | | | | |
|-|-|-|-|-|
| | Current through (Slow motor) | Current through (Midpoint 1) | Current through (Midpoint 2) | Current through (Fast motor) | 
| LED1 (_Ic_) | 0.03mA|1.2mA|13mA|18mA|
| R2 (_Ib_) |0.09mA|0.08mA|0.05mA|0.15mA| 
| Gain (_Ic_/_Ib_) |0.333|15 |260 |120| 


## Discussion
### Part 1
Discussion Question 1: How does the current through the LED compare between circuits 1 and 2?

The current through the LED is the same in both circuits. The current calculated is 11.5mA with the switch on, and 0mA with the switch off in circuit 1. Circuit 2 had measured values of 13 and 0mA, respectively. The values between circuit 1 and 2 when the switch is on were extremely close to one another. 

Discussion Question 2: The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. how does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?

We measured VCE in first circuit with an LED directly connected to a switch. This value was recorded to be 0.012V when the switch is on and 3.68V when the switch is off. 0.012V is 1% of the value in the datasheet. I think this transistor is operating in the saturation region because the measured value is much lower than when the switch is off. The transistor is controlling the current and the switch turns it "on" and "off". 

When the fine control in the power supply was used to ensure the transistor is in the saturated region the current remained constant. 

This graph shows the input voltage compared to the voltage of the transistor at the collector. 
![image](https://github.com/user-attachments/assets/5266b6cf-a9fd-4aef-a907-930cc8d2473e)

This graph shows the input voltage compared to the current through the LED.
![image](https://github.com/user-attachments/assets/73b1f115-4662-4991-bece-c1cf901252ce)

This graph shows the input voltage compared to the gain for the figure 6 circuit. 
![image](https://github.com/user-attachments/assets/1c7e6039-0204-431f-85c1-1e2f213ef896)


### Part 2
Discussion Question 1: What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED?

VCE when the motor is in the fast setting is 0.114V. This value is larger than the 0.012V measured in the initial circuit. Both voltages are in the saturated region of the transistors because they are fractions of their initial value. 

Discussion Question 2: How much current is going through the motor in the Fast
setting? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?

There are 18mA going through the motor in the Fast setting. The current the LED circuit used was 13mA. These values are very close and show the current flowing through when the transistor is in the saturated region. The current is constant in the saturated region. The transistor switch would still be required to control the motor since the motor draws more current than the LED. 

This graph shows the voltage at T6 compared to the voltage going into the collector of the transistor.
![image](https://github.com/user-attachments/assets/7138fa6d-cca4-48d2-9e28-dac6c94fa81a)

This graph shows the voltage at T6 compared to the current through the motor.
![image](https://github.com/user-attachments/assets/ee946b9a-f9f5-46af-a957-47683348ca1c)

This graph shows the voltage at T6 compared to the gain.
![image](https://github.com/user-attachments/assets/1efff82b-fe87-475d-a97b-cf9c45937194)



______

## Conclusion
In this lab, we were shown how to utilize two new circuit components: the transistor and the potentiometer. A transistor is typically used to both amplify and/or switch electrical signals. Practical know-how of transistors is necessary due to their utilization in the field of engineering. A potentiometer was also included in this lab's curriculum. Typically, potentiometers enable voltage manipulation. Both components were utilized in this lab in two major parts. In part 1, our first circuit consisted of an LED and a switch in series, and we built a second circuit including an LED, a switch, and a transistor. Our observations for part 1 indicated that regardless of the transistor's presence, the switch had the same effect on the LED. In part 2 of the lab we constructed a circuit including an LED, a transistor, and the potentiometer. Using the circuit we constructed, we measured voltage when the LED was at its dimmest and brightest, then observed voltage drops for two midpoints. The _Ic_ produced by a transistor in a real-world situation fluctuates with _Vce_, making gain constant, but one would not expect gain to be constant in an ideal transistor. Overall, this lab gave us successful real-world experience with transistors and potentiometers. 
