<html>
<body>
<img src="./img/software.jpg" alt="Software" width="800" height="500"> 
<p>
This page discusses the software written for the TWIPe robot. The software can be braodly divided into two categories. The first category is the embedded software that runs on the robot's main processor. THis is the software that we will be documenting in these wiki pages. The second category is the control/monitoring software that runs on a remote device. That software will be discussed ina seperate wiki and a link will be put here when that informaiton is ready.

<h1>High level Information</h1>
This project complies with VA3WAM standards so high level information about the robot code can be found in the general wiki. Here are the key points of interest:
<ul>
<li><a href="https://github.com/va3wam/va3wam.github.io/wiki/Software-Languages-&-Tools">Languages and Tools</a></li>
<li><a href="https://github.com/va3wam/va3wam.github.io/wiki/Software-Coding-Standards">Coding Standards</a></li>
<li><a href="https://github.com/va3wam/va3wam.github.io/wiki/Software-Version-Control">Software Version Control</a></li>
<li><a href=""></a></li>
<li><a href=""></a></li>
</ul>

<h1>Features</h1>
The main functional features of the TWIPe robot are balancing and wifi communication 

<h2>Balancing</h2>
TWIPe uses PID to balance using data from an IMU to drive stepper motors. You can read about different balancing methods as well as the orientation of the IMU for this robot <a href="https://github.com/va3wam/va3wam.github.io/wiki/Balancing-Methods.md">here</a>.

<h2>WiFi Communication</h2>
TWIPe uses bidirectional MQTT QOS1 over WiFi to send telemetry and configuration data as well as to recieve remote commands. 
</p>
</body>
</html>