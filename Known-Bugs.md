<img src="https://user-images.githubusercontent.com/15971916/27759798-fac06c90-5e41-11e7-9eca-38df4f73c1c1.png" align="right">

This page list all the bugs currently observed in the project. <br>
Bugs have 2 types:
- Known bugs - problems that are not being handled at the moment. 
- bugs - problems that _might_ be handled at the moment (the status might change while debugging since we need to assess the worth of a bug fix against the time needed to detect the root of the problem.)

### Known Bugs
<u>Problematic Presentation on Widget</u> <br>
Description: labels of text in the widget can hover over one another, making information less readable<br>
Status: **not being debugged** - the problem is from the underling widget library used, and cannot be changed on our project's level.<br>
Issue: N/A


<u>Lag in Information Sending in Sensors on High Send Rate</u> <br>
Description: title.<br>
Status: **not being debugged** - this is part of the design - sensors are simulated with buffer to allow limiting the amount of messages sent in a short period of time to prevent spamming the system <br>
Issue: N/A

### Bugs
<u>None-Dynamic ACU Update</u> <br>
Description: The only sensor to receive instructions is the last one to be added. It's as if the instruction handler uses the alias of the last sensor only.<br>
Already checked:<br>
- there are state objects to each sensor (they do not point to the same instance)<br>
- the system sends instruction to the right sensor (the chosen alias)<br>

Status: **in debugging** <br>
Issue: [#230](https://github.com/TechnionYP5777/Smartcity-Smarthouse/issues/230)

