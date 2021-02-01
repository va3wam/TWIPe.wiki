<html>
<body>
<img src="./img/twipe.jpeg" alt="Twipe Robot" width="800" height="500"> 
<p>
This wiki is all about the TWIPe robot. 

<h2>Goals</h2>
The design goals of this iteration of robot build on the goals of the last iterstion and are as follows:
<ul>
    <li>Establish an outsource sevice for PCB fabrication</li>
    <li>Build a robot chassis in plastic</li>
    <li>Implement a quick-release battery system</li>
    <li>Implement best practices and standards for VA3WAM projects</li>
    <li>Achieve stable MQTT QOS1 bi-directional communication with an embedded system</li>
    <li>Create a stable PID balancing algorithm</li>
    <li>Understand and document motor power and torque requirements for balancing</li>
</ul>

<h2>Design</h2>
<img align="left" src="./img/twipe.jpeg" width="300" height="300">
<p>
TWIPe's chassis measures 8.5" tall by 5.25" wide by 3.75" deep. When the wheels are attached to TWIPe the robot's height measures 8.625" tall. TWIPe features a quick connect battery connector for fast battery changes. It also features a body milled from Acetron GP. We selected this material because it has dimensional stability through a wide range of temperatures, is a safe material to handle and it is easy to mill. The photo on the right shows the chassis that has been milled. This is the first generation of robot with multiple copies available. This is all thanks too the work done to make a repeatable manufacturing process. For the first time multiple contributors in different physical locations  can work on the same code base safe in the knowledge that ther test platform is identical to others working on the project.
</p>
<p>
<h2>Front Panel</h2>
<img align="right" src="https://github.com/va3wam/TWIPe/blob/master/img/FrontPanel.png" width="400" height="250">
The front panel features four coloured buttons and a <a href="https://en.wikipedia.org/wiki/USB">USB 2.0 Type B socket</a>. The USB socket connects to the Huzzah32 development daughter board. The buttons are both input devices and LEDs that provide some  information. The following table summarizes what the buttons and their accompanying LEDs do.

<table>
<tr>
<th>Button Colour</th>
<th>Pushed In</th>
<th>Pushed Out</th>
<th>Illuminated</th>
<th>Extinguished</th>
</tr>
<tr>
<td>White</td>
<td>Battery power CONNECTED</td>
<td>Battery power DISCONNECTED</td>
<td>12V power IS available</td>
<td>12V power IS NOT available</td>
</tr>
<tr>
<td>Red</td>
<td>5V power comes from battery</td>
<td>5V power comes from USB console</td>
<td>5V power IS available</td>
<td>5V power IS NOT available</td>
</tr>
<tr>
<td>Green</td>
<td>ESP32 is being RESET</td>
<td>ESP32 in NOT being RESET</td>
<td>Selected 5V power is going to ESP32</td>
<td>Selected 5V power is NOT going to ESP32</td>
</tr>
<tr>
<td>Amber</td>
<td>S/W readable pin is HIGH</td>
<td>S/W readable pin is LOW</td>
<td>S/W has turned ON the light</td>
<td>S/W has turned OFF the light</td>
</tr>
</table>
</p>
<h2>Voltage Settings</h2>
<ol>
<li>Motor power is 12VDC</li>
<li>DVR8825 vref setting is 0.85VDC</li>
</ol>
</html>
