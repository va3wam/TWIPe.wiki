<html>
<body>
<img src="./img/workshop.jpeg" alt="Workshop" width="800" height="500"> 
<p>

This page discusses the hardware used for the TWIPe robot.

<h1>Motors</h1>
TWIPe uses stepper motors to drive the wheels for balance and locomotion. A future plan is to also use servo motors for head movement

<h2>Stepper Motors</h2>
We have now experimented three different stepper motor models. All three motors use the <a href="https://en.wikipedia.org/wiki/National_Electrical_Manufacturers_Association">National Electrical Manufacturers Association (NEMA)</a> frame sizing specification <a href="https://reprap.org/wiki/NEMA_17_Stepper_motor">NEMA17</a>. Stepper motors are known as open loop because there is no feedback mechanism that can be used to determine if the command to rotate the motor coils results in actual rotation or not. This has proven to be an issue for us as we have been using what we now understand to be under powered motors for our balancing robots up until this point. We are in the process of becoming a little more methodical in selecting our motors using a more traditional engineering approach. Here are some helpful links that have helped guide us during this process.

<ul>
<li>General discussion on motors and some calculations for speed and torque <a href="https://www.instructables.com/id/Complete-Motor-Guide-for-Robotics/">here</a></li>
<li>General discussion on stepper motors <a href="https://learn.adafruit.com/all-about-stepper-motors/types-of-steppers">here</a></li>
<li>How to find the centre of mass <a href="https://nb.khanacademy.org/science/physics/linear-momentum/center-of-mass/v/center-of-mass-equation">here</a></li>
<li>How to find torque for angled forces <a href="https://www.khanacademy.org/science/ap-physics-1/ap-torque-angular-momentum/torque-and-equilibrium-ap/v/finding-torque-for-angled-forces">here</a></li>
<li>A very detailed set of calculations of TWIP torque <a href="https://robotics.stackexchange.com/questions/12848/force-calculations-for-a-wheeled-robot">here</a></li>
</ul>

<h3>First Model Used</h3>
<img align="left" src="./img/rbsoy03-soyo-unipolar-stepper-motor_1.jpg" width="200" height="200">
The motor that we first tried to balance with was the SY42STH38-0406A manufactued by <a href="https://www.robotshop.com/en/soyo-en.html">SOYO</a>. It can be <a href="https://www.robotshop.com/en/rbsoy03-soyo-unipolar-stepper-motor.html">sourced</a> from the <a href="https://www.robotshop.com/en/">Robot Shop</a>. The specification for this motors is <a href="https://github.com/va3wam/TWIPi/blob/master/General/doc/unipolar_stepper_motor-specs.pdf">here</a>. This motor is what is called a <a href="https://en.wikipedia.org/wiki/Unipolar_motor">uni-polar</a> stepper motor, meaning that the motor has 4 coils. The stepper motor driver that we are using (see <a href="https://github.com/va3wam/TWIPe/wiki/Circuitry">Circuit wiki page</a> for details) is designed for bi-polar stepper motors so we used a compromise wiring technique that effectively treated this motor as if it was bi-polar. We always wondered how much torque we were sacrificing by doing this but it was not until we tried the second motor. <b>This motor handles 0.4Amps per coil.</b>

<h3>Second Model Used</h3>
The second motor that we tried out was the 17HS13-0404S1. The specification for this motor is <a href="https://www.omc-stepperonline.com/nema-17-bipolar-18deg-26ncm-368ozin-04a-12v-42x42x34mm-4-wires-17hs13-0404s1.html">here</a>. These motors like the first ones seemed to be very under powered. It was at this point that we started to educate ourselves about motor torque using many sources including those noted above. 

<h3>Third Model Used</h3>
<img align="right" src="./img/makeblockStepperMotor.jpg" width="200" height="200">The current motors that we are using are <a href="https://www.makeblock.com/project/42byg-stepper-motor">Makeblock 42BYG</a>. The specification for this motor is <a href="https://www.makeblock.com/project/42byg-stepper-motor">here</a>. This motor is what is called a <a href="https://en.wikipedia.org/wiki/Bipolar_electric_motor">bipolar</a> stepper motor. Bipolar motors have a single winding per phase. The current in a winding needs to be reversed in order to reverse a magnetic pole, so the driving circuit must be more complicated, requiring a h-bridge.
<p>
In selecting this motor we educated ourselves about servo motors and came to realize that those technical specs provide very helpful information. The capabilities and servo motors vary widely and you need to understand the physical characteristics and capabilities of your application in order to purchase an appropriate motor. In our case we still do not know if we have this all right but we think we need motors with 0.8 Oz-inch torque (need to fact check this and maybe even create a wiki page with all the formulas and values that we used. The key thing we had issue with was the torque of the previous two motors. Torque is controlled by the amps you send to the coils (measured on amps) just like speed is controlled by the amount of voltage you pass to the coils (measured in voltage). Both of the first two motors were rated at 0.4A per coil. <b>These new motors are rated for 1.7A per coil</b>. Testing so far indicates that we are indeed seeing more torque with the new motors. Further details about this are found in the motor controller section elsewhere in this wiki. There are two coil pairs in this motor. The BLACK & GREEN wires connect to one coil. The BLUE and RED wires connect to the second coil.   

<h3>Servo Motors</h3>
We plan to add an articulated head to TWIPi in the future. The motor that we are using during the prototype phase is the Miuzei Micro Servo 9g. The specification for this motor is <a href="http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf">here</a>. We drive them using the Adafruit PCA9685 16 channel servo driver. The details for this driver can be found <a href="http://www.ee.ic.ac.uk/pcheung/teaching/DE1_EE/stores/sg90_datasheet.pdf">here</a>.

<h1>Switches</h1>
<img align="left" src="./img/amberButton.jpg" width="100" height="100">
The switches that are used on the front panel of the TWIPe robot are manfufactured by <a href="https://www.nkk.com/">NKK Switches</a>. The specification for these switches are in this <a href="./doc/UB Single LED.pdf">product specification</a>. They an be sourced from Digikey as follows:

<table>

<tr>
<td>
WHITE switch
</td>
<td>
 <a href="https://www.digikey.ca/product-detail/en/UB16SKW035D-JB/360-3177-ND/4512850?utm_medium=email&utm_source=oce&utm_campaign=3042_OCE20RT&utm_content=productdetail_CA&utm_cid=966626&so=63209364&mkt_tok=eyJpIjoiTldZM05qZ3hNR1k1TmpVMCIsInQiOiJ3YjRsS2NOWGV5RVlycXdGd1JMOGpHcmVCbUdUUzdzY2pEb01nRzJ6UzFRM2sxeDc4YnlnOURaSTFVTW1LeUdvZVpBXC8xakUzQ1o5XC85Zm5pNkNsb083UTYwZkwxZW9tUE9tbHcwblNBaUNhWVhySjY2WnE1ZlNuTXZVdFhQczE0In0%3D">Product Page</a>. 
</td>
</tr>

<tr>
<td>
RED switch
</td>
<td>
 <a href="https://www.digikey.ca/product-detail/en/UB16SKG035C-CC/UB16SKG035C-CC-ND/1027348?utm_medium=email&utm_source=oce&utm_campaign=3042_OCE20RT&utm_content=productdetail_CA&utm_cid=966626&so=63209364&mkt_tok=eyJpIjoiTldZM05qZ3hNR1k1TmpVMCIsInQiOiJ3YjRsS2NOWGV5RVlycXdGd1JMOGpHcmVCbUdUUzdzY2pEb01nRzJ6UzFRM2sxeDc4YnlnOURaSTFVTW1LeUdvZVpBXC8xakUzQ1o5XC85Zm5pNkNsb083UTYwZkwxZW9tUE9tbHcwblNBaUNhWVhySjY2WnE1ZlNuTXZVdFhQczE0In0%3D">Product Page</a>. 
</td>
</tr>

<tr>
<td>
GREEN switch
</td>
<td>
 <a href="https://www.digikey.ca/product-detail/en/UB16SKG035F-FF/UB16SKG035F-FF-ND/1027350?utm_medium=email&utm_source=oce&utm_campaign=3042_OCE20RT&utm_content=productdetail_CA&utm_cid=966626&so=63209364&mkt_tok=eyJpIjoiTldZM05qZ3hNR1k1TmpVMCIsInQiOiJ3YjRsS2NOWGV5RVlycXdGd1JMOGpHcmVCbUdUUzdzY2pEb01nRzJ6UzFRM2sxeDc4YnlnOURaSTFVTW1LeUdvZVpBXC8xakUzQ1o5XC85Zm5pNkNsb083UTYwZkwxZW9tUE9tbHcwblNBaUNhWVhySjY2WnE1ZlNuTXZVdFhQczE0In0%3D">Product Page</a>. 
</td>
</tr>

<tr>
<td>
AMBER switch
</td>
<td>
 <a href="https://www.digikey.ca/product-detail/en/UB16SKG035D-DD/UB16SKG035D-DD-ND/1027349?utm_medium=email&utm_source=oce&utm_campaign=3042_OCE20RT&utm_content=productdetail_CA&utm_cid=966626&so=63209364&mkt_tok=eyJpIjoiTldZM05qZ3hNR1k1TmpVMCIsInQiOiJ3YjRsS2NOWGV5RVlycXdGd1JMOGpHcmVCbUdUUzdzY2pEb01nRzJ6UzFRM2sxeDc4YnlnOURaSTFVTW1LeUdvZVpBXC8xakUzQ1o5XC85Zm5pNkNsb083UTYwZkwxZW9tUE9tbHcwblNBaUNhWVhySjY2WnE1ZlNuTXZVdFhQczE0In0%3D">Product Page</a>. 
</td>
</tr>
</table>

<h1>Nuts and Bolts</h1>
In this robot we managed to standardize on a small number of not and bolt sizes but in future projects we will reduce the variation even more. For now however, the bolt sizes for motor mounting and chassis construciton are different.

<h2>Main Body Screws</h2>
We will be screwing into 1/4" ends so we need to stick with a smaller screw diameter. For now  we went with these screws which are readily available to Lowes. In the future we will use M3 screws as they seem to be a good size and popular with most hardware such as servo motors. For now however, here is what we have used. <a href="https://www.hpaulin.com/4-40-x-1-2-round-head-square-slot-drive-machine-screw-zinc-plated">HPaulin 4-40 x 1/2" Round Head Square/Slot Drive Machine Screw-Zinc Plated</a> which as a thread pitch of 40. We do not like the square/slot heads as they easily strip and we do not like the zinc plated material as we have had heads come off while screwing them into the tapped holes. Also, we need 1/4" as well as 1/2" lengths. We will go searching for a new 4-40 screw at some point. <b>Note that these bolts call for a 5/64" pilot hole, thugh we have found this to be a bit too tight for tapping into Acetron GP</b>. The basic properties of these screws are as follows:
<ul>
    <li>4-40 x 1/2" Round Head Square/Slot Drive Machine Screw-Zinc Plated</li>
    <li>sku: 1741-043</li>
    <li>Product Group: Screws</li>
    <li>Product Class: Machine Screws</li>
    <li>Diameter: 4</li>
    <li>Thread Pitch: 40</li>
    <li>Length: 1/2"</li>
    <li>Head Type: Round</li>
    <li>Drive Type: Square/Slotted</li>
    <li>Material: Carbon Steel</li>
    <li>Finish: Zinc Plated</li>
    <li>Imperial or Metric: Imperial</li>
    <li>Packaging Option: Packaged</li>
    <li>Pieces Per Package: 100</li>
</ul>

These screws use the <a  href="https://en.wikipedia.org/wiki/Unified_Thread_Standard">Unified Thread Standard</a>. 
This standard has the same 60° profile as the ISO metric screw thread, but the characteristic 
dimensions of each UTS thread (outer diameter and pitch) were chosen as an inch fraction 
rather than a millimeter value. The UTS is currently controlled by ASME/ANSI in the 
United States. 

If you are using Fusion to do your CAD/CAM work then at the very least you need to know 
that the THREAD TYPE is ANSI Unified Screw Threads. For more information about the class designation of threaded holes in Fusion 360 look <a href="https://www.engineersedge.com/thread_strength/thread_classes.htm">here</a>. How to define screw holes in Fusion 360 for the TWIPe robot is documented elsewhere in this Wiki. 

<h2>Motor Mounting Screws</h2>
The MakeBlock 42BYG stepper motors are mounted using M3x8 screws. Each motor requires 4 screws meaning that 8 in total are needed per robot. M3 crews are 3mm in diameter or 0.11811 inches. Use a 1/8" drill bit to create the holes for these screws. This works because the screws fasten to the motor housing not the robot body. By the way, these are some handy links for figuring out what holes sizes to screw and tap:

<ul>
    <li><a href="https://www.jansjewells.com/content.php?content_id=1003">mm to inch conversion</a></li>
    <li><a href="https://www.boltdepot.com/fastener-information/metric-tap-drill-size.aspx"></a></li>        
</ul>
</p>
</body>
</html>