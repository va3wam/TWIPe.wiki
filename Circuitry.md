<html>
<body>
<img src="./img/circuitry.jpeg" alt="Circuit" width="800" height="500"> 
<p>
The TWIPe robot is made up of a power PCB and a main PCB. 
<h1>Main PCB</h1>
<img align="left" src="./img/PCB.jpeg" width="200" height="200">
The PCB for this robot was designed using Eagle and was fabricated using the <a href="https://www.pcbway.com/">PCBWAY</a> fabrication service. The main PCB hosts a couple of child PCBs including the GY521 that handles I2C communication to an MPU6050 chip, the DRV8825 motor controller and the Huzzah32 which hosts the EP32 SOC. Details about these child PCBs can be found <a href="https://github.com/va3wam/va3wam.github.io/wiki/Electronic-Components">here</a>. Please refer to the <a href="https://github.com/va3wam/TWIPe/blob/master/doc/SB7D-power-wiring-2.pdf">wiring diagram</a> to connect the battery power board and main board. 

<h2>Battery Level Monitoring</h2>
The main PCB comes with a power monitoring circuit based on a <a href="https://en.wikipedia.org/wiki/MOSFET">MOSFET</a> taking an analog reading from a <a href="https://en.wikipedia.org/wiki/Voltage_divider">voltage divider</a> circuit. This is a brief summary of how this circuit works and how to derive the battery level from it. I believe MOSFETs work opposite to transistors - set "gate" HIGH to disable, LOW to enable - so initialize the MOSFET GPIO by putting it into a disabled state which turns OFF the voltage divider connection to battery. When you want to read battery value turn ON voltage divider connection to battery
(might need to wait a bit - not sure how fast MOSFET's respond) then read the value from analog to digital converter. Next, convert adc_value to the voltage it represents. The voltage divider has 2200 Ohm resistor on top, and 270 Ohm on bottom. ADC expects analog input in range 0 - 3.3 Volts. ADC produces a proportional output from 0 to 4095 so the real voltage for the adc_value read is: <code>float real_volts = ( adc_value / 4095 ) * 3.3 * ( (270+2200) / 270 )</code> or, more concisely <code>float real_volts = adc_value * 0.007372</code>. Finally, Turn off MOSFET until next reading.   

<h2>Huzzah32 Pin-out</h2>
When writing code for the TWIPe robot it is handy to know the use of each of the pins of the ESP32. You can find that information <a href="https://github.com/va3wam/TWIPe/blob/master/doc/sb7D-pinouts-CPU.pdf">here</a>. 

<h2>Testing Circuit</h2>
To test the PCB please load <a href="https://github.com/va3wam/TWIPeTest">this</a> code into the robot and use the console to see the results of the canned tests.

<h2>Grounding Bug</h2>
The SB7D version of the main PCB has a grounding bug that causes the integrated button LEDs on the robot's front panel to not work properly. A fix for this is to install a jumper wire between capacitor 2 and capacitor 8 as illustrated by the purple line in the following image:
<br>
<img align="left" src="https://github.com/va3wam/TWIPe/blob/master/img//circuit-fix1.png" alt="Jumper fix" style="width:100%"> 
<i>Figure 1: Jumper fix for SB7D PCB</i>

<h1>Power PCB</h1>
<img align="left" src="./img/battery.jpg" width="200" height="200">
The TWIPe robot features a quick connect battery interface designed for the <a href="https://www.canadiantire.ca/en/pdp/mastercraft-20v-max-2-0ah-battery-charger-starter-kit-90w-0547561p.html?rrec=true#spc">Mastercraft 20V max Lithium-ion 2Ah battery</a> 
<img align="right" src="./img/powerRegulator.jpg" width="200" height="200">
and is conditioned and converted to 3.3VDC, 5VDC  and 12VDC via the 
<a href="https://www.droking.com/LM2596-Multiple-Output-Power-Supply-Module-DC-5-40V-to-3.3V-5V-12V-ADJ-4-way-Buck-Converter-Voltage-Regulator-Adapter-Driver-Module">LM2596 Multiple Output Power Supply Module DC 5~40V to 3.3V 5V 12V ADJ 4-way Buck Converter/Voltage Regulator/Adapter/Driver Module</a> manufactured by <a href="https://www.droking.com/">Drok</a>.  
<h1>DRV8825 Motor Controller</h1>
Full details regarding this controller can be found <a href="https://www.pololu.com/product/2133">here</a>. These drivers need to be calibrated to pass the correct current to the motors of the robot.

<h2>Calibration Procedure</h2>
A calibration procedure is required during set up of the controller. The procedure and required circuit is detailed <a href="https://forum.arduino.cc/index.php?topic=415724.0">here</a>. The current target for the controllers is 0.4A for the SY42STH38-0406A stepper motor and 1.7A for the Makeblock 42BYG stepper motor.

<h3>Calculating VREF</h3>
To figure out what the target output of the DVR8825 is. This is required to ensure that the motors are not damaged by passing too much current to the coils of the stepper motors
<p>
For the <b>SY42STH38-0406A</b> stepper motor
<ul>
<li>Constant current rating is 0.4A</li>
<li>Current Limit = VREF x 2</li>
<li>0.4A = VREF x 2</li>
<li>VREF = 0.4AMPs / 2</li>
<li>VREF = 0.2VDC</li>
</ul>
<p>
For the <b>Makeblock 42BYG</b> stepper motor
<ul>
<li>Constant current rating is 1.7A</li>
<li>Current Limit = VREF x 2</li>
<li>1.7A = VREF x 2</li>
<li>VREF = 1.7A / 2</li>
<li>VREF = 0.85VDC</li>
</ul>

<h3>Torque and Speed</h3>
We suspect that the 0.4A motors lack the torque required to effectively balance TWIPe. To increase torque we must increase the current (Amps). To increase speed we must increase voltage. Finally, we have learned that torque drops as speed increases. 
<p>
To try all of this theory out we are going to try out two robots, one with the SY42STH38-0406A uni-polar stepper motors rated at 0.4A and one with the Makeblock bi-polar 42BYG stepper motors rated at 1.7A. The 1.7A motors should give us effectively 4 times the current which we hope will produce the additional torque that we need for TWIPe. 
<p>
The DRV8825 motor controller can handle voltages ranging from 4 to 45VDC as well as current up to 2.5 AMPS. If the stepper motor is used in single step mode the motor driver only passes 71% of the current to the coils so we think we can set the current limit slightly higher which will give us another modest boost in torque. Here are the values and formulas we are using for TWIPe with the new motors:

<ul>
<li>Vref (read with a multi meter at the POT) = 1/2 maximum current</li> 
<li>In single step mode we only pass 71% of the configured current limit</li>
<li>We can increase the current limit on the motor controller knowing that only 71% of the current is passed to the motors</li>
</ul>

We can calculate the available torque for the Makeblock bi-polar 42BYG stepper motors as follows. Set the DRV8825 to Vref = 0.5(1.7*(100/71)) ~= 1.2V. This in turn passes 1.7A to the motor. We know that this motor is rated with a holding torque of 40N.cm (56oz-in). 
<p>
We can calculate the available torque for the SY42STH38-0406A uni-polar stepper motor as follows. Set the DRV8825 to Vref = 0.5(0.4*(100/71)) ~= 0.28V. This in turn passes 0.4A to the motor. We know that this motor is rated with a holding torque of 37oz-in.
<p>
We suspect that the SY42STH38-0406A uni-polar stepper motor was not achieving the advertised torque at the speed we were using it at. We hoppe that the Makeblock bi-polar 42BYG stepper motor will achieve its torque rating with the current we will pass it. 

<h3>Detent Torque</h3>
One last note about torque. We have also learned that the maximum torque that can be achieved once the motor is moving at low speeds (which we will assume is any speed we need to balance on the spot) is calculated as follows:
<code>
Holding torque - 2 * Detent torque = 40N.cm - 2 * 2.2N.cm = 35.6N.cm
</code>

This is relevant once we get beyond simply trying to balance on the spot and actually try to move about with TWIPe. 

<h3>Testing Results</h3>
With the new motor we calibrated the DRV8825 to  1.2VDC. This resulted in a noticeable increase in torque but we also noted that only 0.8AMPs were being drawn from the power supply being driven at 12VDC. We then tried increasing the calibration number to see if we could draw 1.7AMPS from the power supply. At over 1A being drawn the motor stopped spinning. As we gradually reduced the AMPs being passed the motor would run for a bit then stop. We think this was the DRV8825 using thermal protection and cutting out until it cooled down. When we reduced the calibration number back to 1.2V and the power supply indicated that it was passing 0.8AMPS then the motor ran without cutting out so we assume that the DRV8825 is no longer over heating.

<h2>Wire up tuning circuit</h2>
Use this diagram to wire up the calibration circuit
<a href="https://github.com/va3wam/TWIPi/blob/master/img/DVR8825-calibrate.png">DVR8825 calibration</a>

<h2>Probe and Calibrate</h2>
<ul>
<li>Set your multi meter to read DC voltage</li>
<li>Put the negative probe to ground and the positive probe to the POT</li>
<li>Turn the POT until the meter reads 0.2V (200 mV)</li>
</ul>

</p>
</html>
