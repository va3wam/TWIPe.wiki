<html>
<body>
<img src="./img/balance.jpg" alt="Scale" width="800" height="500"> 
<p>
This page discussed different balancing methods that can be used for a TWIP robot.

<h2>Approaches</h2>
<ol>
    <li>PID control</li> 
    <li>Linear-Quadratic Regulator (LQR)</li> 
    <li>Slide Mode Control (SMC).</li>
    <li><a href="https://en.wikipedia.org/wiki/State-space_representation">State Space Representation</a></li>
</ol>

<h2>Our Approach</h2>
We are currently using the <a href="https://en.wikipedia.org/wiki/PID_controller">PID control</a> approach using a <a href="https://en.wikipedia.org/wiki/PID_controller#Manual_tuning">manual loop tuning method. 

<h2>White paper</h2>
This is a <a href="https://www.researchgate.net/publication/299282248_Controllers_Comparison_to_stabilize_a_Two-wheeled_Inverted_Pendulum_PID_LQR_and_Sliding_Mode_Control">study</a> comparing the three approaches. You can see a <a href="https://github.com/va3wam/TWIPi/blob/master/General/doc/1-s2.0-S0957415815000963-main.pdf">PDF</a> of the study kept in this repository as well. The study concludes that 

<code>
SMC presented the best ISE for both cases, without disturbances and with disturbances. From implementation point of view, LQR and SMC are easy to design, and PID does not need a model to be tuned. The Two-wheeled Inverted Pendulum is a good teaching tool for learning conventional and modern 
control strategies.
</code> 

The study uses the simulation software Simulink Metlab which we have also discussed in the past.

This thesis seems to use concepts from links above, see <a href="https://scholarworks.umass.edu/cgi/viewcontent.cgi?article=1112&context=masters_theses_2">chapter 4</a>.
<b>Note that this paper advocates using LQR vs PID as a controller approach, something that we have chatted about in the past, and which is discussed <a href="http://citeseerx.ist.psu.edu/viewdoc/download?doi=10.1.1.545.6096&rep=rep1&type=pdf">here</a></b>

<h2>Balancing Axis</h2>
The TWIPe robot has an MPU6050 IMU inside it that it uses to determine its orientation in space. The following diagram illustrates this orientation. <b>Note - this diagram is not correct. The robots leaning happens around the X (roll) axis. Turning left and right is tracked with the Z (yaw) axis</b>. When the robot is laying on its front the IMU reads 0 degrees. When the robot is standing straight upright the IMU reads 90 degrees. When the robot is layng on its back the IMU reads 180 degrees.
<img src="./img/SB7D-IMU-directions.jpg" alt="Orientation" width="800" height="500">
</p>
</html>