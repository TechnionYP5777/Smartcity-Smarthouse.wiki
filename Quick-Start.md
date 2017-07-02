### Quick Demo Installation
- Run the Smarthouse with example application
  Down load [`ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01-ALL_APPS/ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar) and run it with `java -jar ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar`.

  2 applications should open: the [Smarthouse](System-Overview) and the [Sensor Simulator](Sensor-Simulator).

![full_sys](https://user-images.githubusercontent.com/15971916/27771599-854d8726-5f5a-11e7-85d3-273836a26aed.gif)

- Run a clean version of the Smarthouse
  - [Install some applications on it](Home-Owner-Manual#installing-applications)
  - [Simulate your own sensors](TODO!!!!)
- Run example applications in developer mode
  Download [Runnable.Apps.zip](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01-SNAPSHOT/Runnable.Apps.zip):
   ```
   ACU-1.01-jar-with-dependencies.jar
   Calculator-1.01-jar-with-dependencies.jar
   Sos-1.01-jar-with-dependencies.jar
   Stove-1.01-jar-with-dependencies.jar
   Vitals-1.01-jar-with-dependencies.jar
   ```
   The zip contains runnable applications created by 3<sup>rd</sup> party developers. For the developer's convenience, they run in _developer mode_ They run in developer mode. To learn how to create your own applications, go to [here](TODO).

### System Overview
<!--<img src="https://user-images.githubusercontent.com/15971916/27771334-75da9694-5f55-11e7-8bc6-5cdbf695ebdc.png" align="right">-->

<img src="https://user-images.githubusercontent.com/15971916/27747769-5b187816-5dd5-11e7-951e-983dd8516799.png" align="right" width="150" height="150">

<div align="justify">
The <b>Smarthouse</b><sup>TM</sup> is an automatic home management system. It communicates between physical senors in the house to applications configuring and controlling those sensors, allowing the owner to increase the automation of his day-to-day life. <br/>
In order to efficiently communicate the information between those components, We've implemented an <b>OS-like system</b> that runs a local sensors-server, contains an <a href="https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/The-Smathouse's-File-System">event driven file-system</a> and an access control mechanism.
</div>

### Our Customers
We aim our project 


### The System's Components
- [**The System Core**](The-System-Core)
- [**The File System**](The-Smathouse's-File-System)
- [**The Sensors Server**](The-Sensors-Server)
- [**The Cloud Database**](The-Cloud-Database)
- [**Applications**](The-Applications)

<p align="center">
<!--<img src="https://user-images.githubusercontent.com/15971916/27762611-5390527c-5e7e-11e7-91e4-1a8c599949a7.png" align="center" width="400" height="200">-->
<!--
<img src="https://user-images.githubusercontent.com/15971916/27763154-cec39d0c-5e86-11e7-9b1f-1d2ac3af88c7.png" align="center" width="600" height="300">
-->
<img src="https://user-images.githubusercontent.com/15971916/27763220-08b84f84-5e88-11e7-92dc-026309d850c1.png" align="center" width="600" height="300">
</p>