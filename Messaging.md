<html>
    <body>
        <img src="./img/MQTT.jpg" alt="MQTT" width="800" height="500"> 
        <p>
        This page discusses the messaging protocol used for the TWIPIe robot.
        </p>

        <h2>Messaging Infrastructure</h2>
        Twipe subscribes to the topic tree twipeMAC/commands of an MQTT broker (where MAC is the MAC address of the
        WiFi radio in the robot. It receives all incoming messages and parses them. If it recognizes the command
        it acts on it. If it does not recognize the command it ignores it. 

        <h2>Twipe Command Console</h2>
        You can use a generic MQTT client such as MQTTfx to monitor and configure Twipe remotely. Alternatively you 
        can find a custom control console in the source directory for Twipe. This console app is in the sub-directory
        webClient/commandConsole/twipeConsole.html. When you run this in your browser you will see a command console 
        that makes it easier to monitor and configure the robot remotely. In order to use this application there
        is some environment set up required.

        <h3>Mosquitto</h3>
        While you can use any MQTT broker to communicate with Twipe, we will discuss how to use Mosquitto running on
        a Raspberry Pi here. The first thing you need to do with Mosquitto is enable websockets. If you are using
        version 1.5.7 or newer then MQTT already supports websockets and just needs to be configured. If you are
        using an earlier version of Mosquitto you may need to upgrade to get websocket support. Note that these
        instructions were tested on a Raspberry Pi 3 B v1.2.

        Any file with a .conf extension located in the /etc/mosquitto/conf.d will be processed when the mosquitto
        service starts. We'll creat a config file called websocket. To do this ssh into your Raspberry Pi and then
        create the file using the command <i> nano /etc/mosquitto/conf.d/websocket.conf </i>. This is what you need
        to put into the config file:

        <code>
        listener 9001
        protocol websockets
        listener 1883
        protocol mqtt
        </code>

        Save and exit the config file. To load the new configuration you must restart the Mosquitto service by typing 
        <i>sudo systemctl restart mosqiotto</i>. To subscribe to all topics on the MQTT broker from your terminal 
        session type the command <i>mosquitto_sub -v -t '#'</i>.

        At this point you have enabled your Mosquitto MQTT broker to accept both MQTT connections (which the Twipe
        robot uses) and Websocket connections (which the Twipe Command Console app uses). This means that you can
        now send and receive messages to/from Twipe with the web application.    
         
        <h2>Supported Commands</h2>
        The following table shows all of the supported commands that you can send to the Twipe robot.
        <table>
            <tr>
                <th>Activity</th>
                <th>DataFlow</th>
                <th>MQTT Topic Name</th>
                <th>Payload</th>
            </tr>
            <tr>
                <td>Balancing</td>
                <td>Telemetry</td>
                <td>balancing/telemetry</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Set Control Params</td>
                <td>commands</td>
                <td>setVar,&lt;name&gt;,&lt;value&gt;</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Get Control Params</td>
                <td>commands</td>
                <td>getBalParms</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Reply Control Params</td>
                <td>balancing/replyControlParams</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>
                <td>Navigation</td>
                <td>Telemetry</td>
                <td>navigation/telemetry</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>    
                <td>&nbsp;</td>
                <td>Set Control Params</td>
                <td>commands</td>
                <td>setVar,&lt;name&gt;,&lt;value&gt;</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Get Control Params</td>
                <td>commands</td>
                <td>getNavParms</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Reply Control Params</td>
                <td>navigation/replyControlParams</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>
                <td>Health</td>
                <td>Telemetry</td>
                <td>health/telemetry</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>    
                <td>&nbsp;</td>
                <td>Set Control Params</td>
                <td>commands</td>
                <td>setVar,&lt;name&gt;,&lt;value&gt;</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Get Control Params</td>
                <td>commands</td>
                <td>getHthParms</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Reply Control Params</td>
                <td>health/replyControlParams</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>
                <td>Configuration</td>
                <td>Set Control Params</td>
                <td>commands</td>
                <td>setVar,&lt;name&gt;,&lt;value&gt;</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Get Control Params</td>
                <td>commands</td>
                <td>getCfgParms</td>
            </tr>
            <tr>
                <td>&nbsp;</td>
                <td>Reply Control Params</td>
                <td>configuration/replyControlParams</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
            <tr>
                <td>Spreadsheet Support</td>
                <td>comment records</td>
                <td>spreadsheet/comment</td>
                <td>&lt;var1,var2...&gt;</td>
            </tr>
        </table>
    </body>
</html>