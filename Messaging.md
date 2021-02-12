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