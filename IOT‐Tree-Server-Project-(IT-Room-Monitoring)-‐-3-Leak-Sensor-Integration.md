<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">

</head>
<body>
<h1>
  Computer Room Automation Monitoring: Step-by-Step Guide<br>
  <span style="font-size:0.7em;color:#57606a;font-weight:normal;">Part 3: Leak Sensor Integration</span>
</h1>

<p>
  In the previous article, we covered the integration of temperature/humidity sensors using RS485 and Modbus. 
  Now, we will add two leak detection sensor modules to the same RS485 bus on the serial server's COM1 port.
</p>
<h2>1. Wiring Diagram</h2>
<p>
  The two leak sensors are powered by 24V DC from the monitoring cabinet and connected in a daisy-chain 
  fashion using a two-core RS485 cable, as shown below:
</p>
<!-- Original image: wiring diagram -->
<img src="https://i-blog.csdnimg.cn/blog_migrate/48ad3ed9c068d7a08f843b3c8171ed58.png"
     alt="Leak sensor wiring diagram">
<h2>2. Leak Sensor Configuration Overview</h2>
<p>
  According to the manufacturer's datasheet, the factory-default RS485 parameters are:
</p>
<ul>
  <li><strong>Baud rate:</strong> 9600</li>
  <li><strong>Default Modbus slave address:</strong> 5</li>
</ul>
<div class="warning">
  <strong>⚠ Address Conflict:</strong> Both sensors ship with address 5, which will cause a bus conflict. 
  Before powering on, <strong>disconnect one sensor</strong> from the bus so that only the temperature/humidity 
  sensor and a single leak sensor (address 5) are present. After configuring the first sensor and changing 
  its address, you can safely connect the second one.
</div>
<h2>3. Software Configuration</h2>
<p>
  The manufacturer provides the following register map:
</p>
<table>
  <thead>
    <tr>
      <th>Register Addr (Hex)</th>
      <th>PLC/SCADA Addr (Decimal)</th>
      <th>Content</th>
      <th>Access</th>
      <th>Function Code</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>00 00H</td>
      <td>40001</td>
      <td>Alarm Status</td>
      <td>Read</td>
      <td>03H</td>
      <td>0 = normal, 1 = alarm</td>
    </tr>
    <tr>
      <td>00 01H</td>
      <td>40002</td>
      <td>Analog Value</td>
      <td>Read</td>
      <td>03H</td>
      <td>~700 normal; <sensitivity when alarming</td>
    </tr>
    <tr>
      <td>00 02H</td>
      <td>40003</td>
      <td>Sensitivity</td>
      <td>Read</td>
      <td>03H</td>
      <td>200–500</td>
    </tr>
    <tr>
      <td>00 03H</td>
      <td>40004</td>
      <td>Device Address</td>
      <td>Read</td>
      <td>03H</td>
      <td>1–253</td>
    </tr>
    <tr>
      <td>00 04H</td>
      <td>40005</td>
      <td>Baud Rate</td>
      <td>Read</td>
      <td>03H</td>
      <td>1–6 (see table below)</td>
    </tr>
    <tr>
      <td>00 05H</td>
      <td>40006</td>
      <td>Delay Alarm Time</td>
      <td>Read</td>
      <td>03H</td>
      <td>0–65535 seconds (default 0)</td>
    </tr>
    <tr>
      <td style="background:#f0f6ff;">00 02H</td>
      <td style="background:#f0f6ff;">40003</td>
      <td style="background:#f0f6ff;">Set Sensitivity</td>
      <td style="background:#f0f6ff;">Write</td>
      <td style="background:#f0f6ff;">06H</td>
      <td style="background:#f0f6ff;">200–500 (higher = more sensitive)</td>
    </tr>
    <tr>
      <td style="background:#f0f6ff;">00 03H</td>
      <td style="background:#f0f6ff;">40004</td>
      <td style="background:#f0f6ff;">Set Device Address</td>
      <td style="background:#f0f6ff;">Write</td>
      <td style="background:#f0f6ff;">06H</td>
      <td style="background:#f0f6ff;">1–253</td>
    </tr>
    <tr>
      <td style="background:#f0f6ff;">00 04H</td>
      <td style="background:#f0f6ff;">40005</td>
      <td style="background:#f0f6ff;">Set Baud Rate</td>
      <td style="background:#f0f6ff;">Write</td>
      <td style="background:#f0f6ff;">06H</td>
      <td style="background:#f0f6ff;">1:2400, 2:4800, 3:9600, 4:19200, 5:38400, 6:115200</td>
    </tr>
    <tr>
      <td style="background:#f0f6ff;">00 05H</td>
      <td style="background:#f0f6ff;">40006</td>
      <td style="background:#f0f6ff;">Set Delay Alarm Time</td>
      <td style="background:#f0f6ff;">Write</td>
      <td style="background:#f0f6ff;">06H</td>
      <td style="background:#f0f6ff;">0–65535 seconds</td>
    </tr>
  </tbody>
</table>
<p>This register map provides all the information we need for software configuration.</p>
<h3>3.1 Configure the First Leak Sensor & Change Its Address</h3>
<p>
  In the IOT-Tree project, right-click on channel <code>ch1</code> and select 
  <strong>"New Device"</strong>. Fill in <code>Name=leak1</code>:
</p>
<img src="https://i-blog.csdnimg.cn/blog_migrate/d436b7cc1ad389ae8426f8619ea293f9.png"
     alt="Creating new leak sensor device in IOT-Tree">
<p>
  Select the <code>leak1</code> node, then go to the <strong>[Tags]</strong> tab 
  to add the following data tags:
</p>
<table>
  <thead>
    <tr><th>Register</th><th>Content</th><th>Tag Name</th><th>Data Type</th></tr>
  </thead>
  <tbody>
    <tr><td>40001</td><td>Alarm Status</td><td><code>alert_st</code></td><td>int16</td></tr>
    <tr><td>40002</td><td>Analog Value</td><td><code>a_val</code></td><td>int16</td></tr>
    <tr><td>40003</td><td>Sensitivity</td><td><code>sensitivity</code></td><td>int16</td></tr>
    <tr><td>40004</td><td>Device Address</td><td><code>addr</code></td><td>int16</td></tr>
  </tbody>
</table>
<p>Click <strong>"+Add Tag"</strong> for each entry. The result should look like this:</p>
<img src="https://i-blog.csdnimg.cn/blog_migrate/49ddc2445b55d714f02419b529dcd362.png"
     alt="Tags configuration for leak sensor">
<p>
  Since the device's factory address is 5, switch to the <strong>[Properties]</strong> tab, 
  set <code>Modbus Device Address</code> to <strong>5</strong>, and click <strong>"Apply"</strong>:
</p>
<img src="https://i-blog.csdnimg.cn/blog_migrate/b8f4696af00ba66161cf9c1019dbb69c.png"
     alt="Setting Modbus device address to 5">
<p>
  At this point the sensor is configured. Power on the device, click the <strong>"Start"</strong> 
  button in the project, and both the leak sensor and the temperature/humidity sensor should 
  display normal data.
</p>
<p>
  With communication verified, we can now change the sensor's address. Under the <code>leak1</code> 
  node, find the <code>addr</code> tag, enter <strong>15</strong> in the <strong>Write</strong> 
  column input field, and click the write button. When the <strong>Value</strong> column updates 
  to <strong>15</strong>, the new address has been successfully written.
</p>
<div class="note">
  <strong>💡 Note:</strong> After writing the new address, the device will still respond at 
  address 5 until power-cycled. Power off, wait a few seconds, then power back on. The data 
  will stop updating because the software is still polling address 5. Go to the 
  <strong>[Properties]</strong> tab, change <code>Modbus Device Address</code> to <strong>15</strong>, 
  click <strong>"Apply"</strong>, then stop and restart the project. Data will be normal again.
</div>
<p>
  Now you can connect the second leak sensor (which was disconnected earlier, still at default address 5).
</p>
<h3>3.2 Configure the Second Leak Sensor</h3>
<p>
  Since the second sensor also uses address 5 and the first sensor has been moved to address 15, 
  there is no conflict. Rather than repeating the manual setup, IOT-Tree supports a convenient 
  <strong>Copy/Paste</strong> feature.
</p>
<p>
  Right-click on <code>leak1</code>, select <strong>"Copy"</strong>, then right-click on 
  channel <code>ch1</code> and select <strong>"Paste Device"</strong>. A duplicated device 
  node appears under <code>ch1</code> with all tags copied over:
</p>
<img src="https://i-blog.csdnimg.cn/blog_migrate/9e77256d249248769a757ee561cdda40.png"
     alt="Copy device menu">
<img src="https://i-blog.csdnimg.cn/blog_migrate/80ab55967d1dbd08c150aa0f0080f6ae.png"
     alt="Paste device menu">
<img src="https://i-blog.csdnimg.cn/blog_migrate/192cc8bd1f72bbe6b6100c858a71191a.png"
     alt="Device duplicated successfully">
<p>
  Rename the copied device and update its address. Select the new node and modify its properties:
</p>
<img src="https://i-blog.csdnimg.cn/blog_migrate/9f700d79e7ca9176e41078b7aa75ea84.png"
     alt="Modifying duplicated device properties">
<p>
  Click <strong>"Apply"</strong>, refresh the management interface, and the node will be updated.
</p>
<p>
  Power on the device and click <strong>"Start Project"</strong>. All three devices under channel 
  <code>ch1</code> should now display data correctly. Don't forget to attach the sensor cables 
  — one near the ceiling and one on the floor for complete coverage.
</p>
<h2>4. Final Result</h2>
<p>
  With all three sensors configured and communicating, the IOT-Tree project should look like this:
</p>
<img src="https://i-blog.csdnimg.cn/blog_migrate/dddea712f170824d46bf010e88864e35.png"
     alt="Final result showing all three devices online">
<p>
  At this point, we have successfully integrated <strong>one temperature/humidity sensor</strong> 
  and <strong>two leak detection sensors</strong> on a single RS485 bus via the serial server's COM1 port.
</p>
<hr>
<p style="color:#57606a;font-size:0.85em;">
  <strong>Next:</strong> 
  <a href="#">Part 4: Air Conditioner Integration</a>
</p>
</body>
</html>