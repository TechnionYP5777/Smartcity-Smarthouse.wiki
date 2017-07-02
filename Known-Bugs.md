<img src="https://user-images.githubusercontent.com/15971916/27759798-fac06c90-5e41-11e7-9eca-38df4f73c1c1.png" align="right">

This page contains a list of any bug we're currently aware of in the system. You've found a bug? please open an issue with an appropriate label and we'll tend to it ASAP. <br>
Each bug is assigned a severity level. The Levels are: <br>
1. slight<br>
2. low<br>
3. medium<br>
4. high<br>
5. critical<br>
<br>

### Bugs:
1. <u>Problematic Presentation on Widgets</u> <br>
Description: labels of text in the widget can hover over one another, making information less readable<br>
Suspected Cause: the problem is from the underling widget library used, and cannot be changed on our project's level. <br>
Severity: Low<br>
Status: **not being debugged** (due to severity)<br>


2. <u>Lag in Information Sending in Sensors on High Send Rate</u> <br>
Description: title.<br>
Suspected Cause: this is part of the design - sensors are simulated with buffer to allow limiting the amount of messages sent in a short period of time to prevent spamming the system <br>
Severity: Slight (as metioned, part of the design)<br>
Status: **not being debugged** (due to severity)<br>

3. <u>The `ApplicationIncludedHouse` sometimes crashes on loading</u> <br>
Description: title.<br>
Suspected Cause: The send rate of the simulated sensors might be too high for some computers.<br>
Severity: medium <br>
Status: **found a work-around** - please adjust go to `Entry.java` file in that module, and adjust the constant in the `setGeneralStreamingInteval` method:<br>

   ```java
   (25) SensorsSimulator simulator = new SensorsSimulator()
                                     .setGeneralStreamingInteval(TimeUnit.SECONDS.toMillis(5));
   ```

4. <u>House mapping update room dosent work properly</u> <br>
feature broken on current release - dosen't update propearly <br>
Status:fixed on master. <br>

5. <u>New widgets on dashboard won't warp</u> <br>
New widgets go off screen to the right instead of warping to a new line<br>
Status:not fixed yet. <br>