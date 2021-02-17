![MQTT messaging](./img/MQTT.jpg)

This page discusses the messaging protocol used for the Twipe robot.

## Messaging Infrastructure
Twipe uses an MQTT pub/sub model for communicating to the outside world via a 2.4GHz wifi link. You will require an MQTT client in order to monitor and control the Twipe robot.

### MQTT Subscribe
Twipe subscribes to the topic tree twipeMAC/commands of an MQTT broker (where MAC is the MAC address of the
WiFi radio in the robot). It receives all incoming messages and parses them. If it recognizes the command
it acts on it. If it does not recognize the command it ignores it. 

###  MQTT Publish
Twipe publishes to a number of topics on the MQTT broker to provide information about its operating conditions. ```Twipe,<macaddress>/<topic>```, where the mac address comes from the hardware address assigned to the WIFi radio of the ESP32 SOC in the robot. The table below lists each topic that Twipe publishes to.

Topic Tree                   | Use
:----------------------------|:-----------------------------------------------------------
/balTel                      | Outgoing balancing telemetry topic. The command ```setvar,baltelmqtt``` causes these messages to be issued ten times per second. The  command getbalvar  causes the data to be sent once only. See the Balance Telemetry section for details.
/balCtl                      | Outgoing reply to request to get balancing control params via the command ```getbalvar```. See Balance Control section for details.
/navTel                      | Not implemented. Outgoing navigation telemetry topic.
/navCtl                      | Not implemented. outgoing reply to request to get navigation control params.
/hthTel                      | Outgoing health telemetry topic. See Health Telemetry section for details.
/hthCtl                      | Outgoing reply to request to get health control params. See Health Configuration section for details.
/cfgCtl                      | Not implemented. Outgoing reply to request to get configuration control params.
/shtCom                      | Outgoing spreadsheet comment topic. See spreadsheet support section for details.

## Twipe Command Console
You can use a generic MQTT client such as MQTTfx to monitor and configure Twipe remotely. Alternatively you 
can find a custom control console in the source directory for Twipe. This console app is in the sub-directory
webClient/commandConsole/twipeConsole.html. When you run this in your browser you will see a command console 
that makes it easier to monitor and configure the robot remotely. In order to use this application there
is some environment set up required.

## Mosquitto
While you can use any MQTT broker to communicate with Twipe, we will discuss how to use Mosquitto running on
a Raspberry Pi here. The first thing you need to do with Mosquitto is enable websockets. If you are using
version 1.5.7 or newer then MQTT already supports websockets and just needs to be configured. If you are
using an earlier version of Mosquitto you may need to upgrade to get websocket support. Note that these
instructions were tested on a Raspberry Pi 3 B v1.2.

Any file with a .conf extension located in the /etc/mosquitto/conf.d will be processed when the mosquitto
service starts. We'll creat a config file called websocket. To do this ssh into your Raspberry Pi and then
create the file using the command <i> nano /etc/mosquitto/conf.d/websocket.conf </i>. This is what you need
to put into the config file:

```
listener 9001
protocol websockets
listener 1883
protocol mqtt
```

Save and exit the config file. To load the new configuration you must restart the Mosquitto service by typing 
```sudo systemctl restart mosqiotto`` . To subscribe to all topics on the MQTT broker from your terminal 
session type the command `mosquitto_sub -v -t '#'`.

At this point you have enabled your Mosquitto MQTT broker to accept both MQTT connections (which the Twipe
robot uses) and Websocket connections (which the Twipe Command Console app uses). This means that you can
now send and receive messages to/from Twipe with the web application.    
         
## Supported Commands
The following table shows all of the supported commands that you can send to the Twipe robot. These commands must
be directed to the topic tree ```Twipe,<macaddress>/commands```, where the mac address comes from the hardware address assigned to the WIFi radio of the ESP32 SOC in the robot. The MAC address is displayed in the robots left 
OLED if you need to know what it is. Details regarding what each balance command does is provided in the Balance Telemetry section.
 
Command                      | Purpose
:----------------------------|:-----------------------------------------------------------
setvar,balance.pidigain,x    | Balancing configuration. PID tuning. 
setvar,balance.pidicount,x   | Balancing configuration. PID tuning.
setvar,balance.pidpgain,x    | Balancing configuration. PID tuning.
setvar,balance.pidpgain,x    | Balancing configuration. PID tuning.
setvar,balance.piddgain,x    | Balancing configuration. PID tuning.
setvar,balance.slowticks,x   | Balancing configuration. Motor speed control.
setvar,balance.fastticks,x   | Balancing configuration. Motor speed control.
setvar,balance.smoother,x    | Balancing configuration. PID tuning.
setvar,balance.targetAngle,x | Balancing configuration.
setvar,balance.activeAngle,x | Balancing configuration.
setvar,balance.tmrIMU,x      | Balancing configuration.
setvar,balteloff             | Turn off balance telemetry.
setvar,baltelcon             | Turn on balance telemetry and direct it to the local console. You must have a USB console connected to the robot and use a terminal window to see the data.
setvar,baltelmqtt            | Turn on balance telemetry and direct it to the MQTT broker. Sends ten times a second until turned off. See Balance Telemetry section for details. 
setvar,hthmsgoff             | Turns off health telemetry.
setvar,hthmsgcon             | Turns on health telemetry reporting and direct it to the local console. You must have a USB console connected to the robot and use a terminal window to see the data.
setvar,hthmsgmqtt            | Turns on health telemetry and directs it to the MQTT broker.    
getbalvar                    | Causes Twipe to send the value of all variables associated with balancing. This is the same data sent out when you issue the default command ```setvar,baltelmqtt```. See Balance Telemetry section for details. This command only makes sense to use if you have turned off MQTT telemetry data.
geththvar                    | Not fully implemented yet. Causes Twipe to send the message ```no health control variables currently implemented``` to the /hthCtl broker topic tree. Eventually will list values related to the the robots health. See Health Configuration section for fulll details.
geththtel                    | Causes Twipe to send the value of all health related variables. See Health Telemetry section for details.
motor                        | Used to bench test the robots drive motors. See Motor Bench Test section for full details.

## Balance Configuration
If you issue the command ```getbalvar``` then a list of configuration variable values pertaining to the robot balancing algorithm gets sent to the ```/balTel``` topic tree. The configuration data is a single comma delimited message with no spaces around the commas. The following table shows what information 
the message contains.

Parameter           | Meaning
:-------------------|:-------------------------------------------------------------------------------------------
millis              | Time stamp in milliseconds since boot up when message was generated according to the robot 
pGain               | The proportional variable value used in the PID tuning equation
iGain               | The intergral variable value used in the PID tuning equation
iCount              | The number of iGain values used to generate an average
dGain               | The derivative variable value used in the PID tuning equation
slowTicks           | The shortest delay between driver stepper motor pulses (the fastest speed)
fastTicks           | The longest delay between driver stepper motor pulses (the slowest speed)
smoother            | Not presently used
targetAngle         | The angle where the robot is neutrally balanced standing upright.
activeAngle         | The number of degrees away from the targetAngle when the robot will not drive its motors because it considers itself still standing upright. This is used to prevent continual nervous twitching when the robot is just standing still. 
tmrIMU              | Number of milliseconds between robot's attempts to get new DMP data from its IMU. 

## Balance Telemetry
Twipe can generate real time balance telemetry data. Generation of this data can be turned on or off as well as directed to the local console or to an MQTT broker at run time. If you use the command ```setvar,balTelMQTT,1``` then telemetry data and some balance configuration variable values are sent to the ```/balTel``` topic tree ten times a second. The telemetry data is a single comma delimited message with no spaces around the commas. The following table shows what information the message contains.

Parameter           | Meaning
:-------------------|:-------------------------------------------------------------------------------------------
millis              | Time stamp in milliseconds since boot up when message was generated according to the robot 
tm_IMUdelta         | Time (millis) between goIMU() calls.
tm_readFIFO         | How long it took to get the last DMP data packet from the IMU
tm_dmpGet           | How long the dmpGet* call took
tm_allReadIMU       | How long the readIMU call took
tm_OldbalByAng      | How long the PREVIOUS balanceByAngle call took
balance.tilt        | Forward/backward angle of robot, in degrees, positive is leaning forward, 0 is vertical
balance.angleErr    | Difference between current angle (tilt) and desired angle (targetAngle)
balance.pidRaw      | Calculated balance angle PID value before range checking
balance.pid         | Calculated balance angle PID value after range checking (400<pid<400)
balance.pidISum     | The I part of PID
balance.pidDSlope   | The D part of PID
balance.motorTicks  | The number of 20usec ticks before next step of the stepper motors by interrupt level
flagsInHex          | Bit encoded indication of which routines have executed since last readIMU cycle
tm_ROLEDtime        | Time spent in the routine that updates the right OLED since last readIMU cycle
tm_MQpubCnt         | The number of times the MQTTpublish reoutine was executed since last readIMU cycle
tm_uMDtime          | Telemetry measure: time spent in updateMetadata() since last readIMU cycle

## Health Configuration
If you issue the command ```geththvar``` then a list of configuration variable values pertaining to the robot's operating health should get sent to the ```/hthCtl``` topic tree. At this time the logic too do this is in place but the variables themselves are not sent. Instead this message is issued ```no health control variables currently implemented```.

## Health Telemetry
Twipe can generate real time health telemetry data. These messages are only sent out in response to a request sent via the MQTT broker in the form of the ```geththtel``` command. Responses are sent the the MQTT broker topic ```Twipe,<macaddress>/hthTel```, where the mac address comes from the hardware address assigned to the WiFi radio of the ESP32 SOC in the robot. The MAC address is displayed in the robots left OLED if you need to know what it is. 

In response to this command the robot sends a single comma delimited message with no spaces around the commas. The following table shows what information the message contains.

Parameter           | Meaning
:-------------------|:-------------------------------------------------------------------------------------------
millis              | Time stamp in milliseconds since boot up when message was generated according to the robot 
wifiConn            | Number of attempts made to connect to the wifi access point 
wifiDrop            | Number of times a connection to the access point dropped
mqttCon             | Number of attempts made to connect to the MQTT broker
mqttDrop            | Number of times a connection to the MQTT broker dropped
fifoPresent         | Number of times DMP data was requested from the IMU and was available as expected
fifoMissing         | Number of times DMP data was requested from the IMU but was not available as expected
unknownCmd          | Number of unrecognized commands received
leftDrvFault        | Number of fault signals sent from left motor driver
rightDrvFault       | Number of fault signals sent from right motor driver

## Motor Bench Test
Takes the form ```motor,L,R``` where L is the speed of the left motor and R is the speed of the right motor. TO use this command make sure that the robot is on its back and the amber button is pressed in. This command is intended to be used to do speed and torque testing on the motors.

## Spreadsheet Support
If you would like to do some analysis of the balance telemetry data without using the command console app then you can cut and paste raw telemetry data into a spreadsheet. To help with this there is an example Libre Office Calc Spreadsheet located in the /doc/balanceTelemetry directory of the Twipe repository. Subscribe to '#' on the MQTT broker then stand the robot up in order to start capturing data. By way of example, if you are usng Mosquitto as your broker then you can SSH into the host server and issue the command ``` mosquitto_sub -v -t '#' ``` to capture the data. 

As Twipe passes through 30 degrees while you are standing him up he issues the following information:
```
/hthEvt 2255751,0,0,test-event
/shtCom 2255755,PGain,IGain,ICnt,DGain,slow Tks,fast Tks,smooth,tmrIMU,trgt ang,act ang,QOS
/shtCom 2255757,5.00,5.00,17,0.00,800,300,0.00,12,0.00,1.00,1
/shtCom 2255757,IMUdelta,readFIFO,dmpGet,AllReadIMU,OldbalByAng,tilt,angErr,raw pid,pid,Isum,Dslope,MotorInt,runflags,R.O.time,MQpubCnt,uMDtime
```

When you are selecting the data to copy from your terminal session be sure to include the lines sent to the the /shtCom topic tree as the spreadsheet expects this in the raw data. Instructions on how to use the spreadsheet are provided in the Instructions tab. 