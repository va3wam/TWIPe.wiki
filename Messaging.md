![MQTT messaging](./img/MQTT.jpg)
This page discusses the messaging protocol used for the TWIPIe robot.

## Messaging Infrastructure
Twipe subscribes to the topic tree twipeMAC/commands of an MQTT broker (where MAC is the MAC address of the
WiFi radio in the robot). It receives all incoming messages and parses them. If it recognizes the command
it acts on it. If it does not recognize the command it ignores it. 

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
_sudo systemctl restart mosqiotto_ . To subscribe to all topics on the MQTT broker from your terminal 
session type the command `mosquitto_sub -v -t '#'`.

At this point you have enabled your Mosquitto MQTT broker to accept both MQTT connections (which the Twipe
robot uses) and Websocket connections (which the Twipe Command Console app uses). This means that you can
now send and receive messages to/from Twipe with the web application.    
         
## Supported Commands
The following table shows all of the supported commands that you can send to the Twipe robot.

Activity            | DataFlow                | MQTT Topic Name     | Payload
:-------------------|:------------------------|:--------------------|:----------------
Balancing           | Telemetry               | balancing/telemetry | var1,var2 etc...
Operator Control    | Set control paramaters  | commands            | setvar,name,value
Operator Control    | Get control parameters  | commands            | getBalParms
Spreadsheet Support | Spreadsheet analysis    | spreadsheet/comment | var1,var2...
