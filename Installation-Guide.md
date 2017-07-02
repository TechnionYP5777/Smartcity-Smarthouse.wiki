
- [Install the Smarthouse with pre-installed applications](#install-the-smarthouse-with-pre-installed-applications)
- [Install a clean version of the Smarthouse](#install-a-clean-version-of-the-smarthouse)
- [Download and run example applications in developer mode](#download-and-run-example-applications-in-developer-mode)
- [Download the API](#download-the-api)

## Install the Smarthouse with pre-installed applications
In order to view a nice **demo** of the Smarthouse system, download [`ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01-ALL_APPS/ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar) and run it with `java -jar ApplicationsIncludedHouse-1.01-jar-with-dependencies.jar`.

2 applications should open: the [Smarthouse system](System-Overview) (with some pre-installed demo applications) and the [Sensors Simulator](Sensors-Simulator) (with some pre-defined sensors).

![full_sys](https://user-images.githubusercontent.com/15971916/27771599-854d8726-5f5a-11e7-85d3-273836a26aed.gif)

## Install a clean version of the Smarthouse
Originally the Smarthouse system comes without any pre-installed applications.

In order to experience the Smarthouse as a **Smarthouse-owner**, download the clean version from [`System-1.01-jar-with-dependencies.jar`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01/System-1.01-jar-with-dependencies.jar) and run it with `java -jar System-1.01-jar-with-dependencies.jar`.

- Install some applications on the clean Smarthouse

  Download [`Installable.Apps.zip`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01/Installable.Apps.zip) and unzip it:
  ```
  ACU-1.01.jar
  Calculator-1.01.jar
  Sos-1.01.jar
  Stove-1.01.jar
  Vitals-1.01.jar
  ```
  Now you can just Drap&Drop them into the installation area in the Smarthouse. See an example [here](Smarthouse-Owner-Manual#installing-3rd-party-applications-on-the-smarthouse).
- Simulate your own sensors

  With the [Sensors Simulator](Sensors-Simulator) you can simulate your own sensors in order to test the Smarthouse's response to them.

  Download it from [`SensorsSimulator-1.01-jar-with-dependencies.jar`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01/SensorsSimulator-1.01-jar-with-dependencies.jar) and run it with `java -jar SensorsSimulator-1.01-jar-with-dependencies.jar`.
  
## Download and run example applications in developer mode
When a 3<sup>rd</sup> party developer creates an application, he can run it in **developer mode** for testing. Here you can see some examples of that.

Download [`Runnable.Apps.zip`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01-SNAPSHOT/Runnable.Apps.zip) and unzip it:
```
ACU-1.01-jar-with-dependencies.jar
Calculator-1.01-jar-with-dependencies.jar
Sos-1.01-jar-with-dependencies.jar
Stove-1.01-jar-with-dependencies.jar
Vitals-1.01-jar-with-dependencies.jar
```
The zip contains runnable applications created by 3<sup>rd</sup> party developers.

If you are interested in learning how to create your own applications, read about it in the [3<sup>rd</sup> Party Application Developer Manual](3rd-Party-Application-Developers-Manual).

## Download the API
In order to experience the Smarthouse as a **3<sup>rd</sup> party developer** you can also download our API and develop your own application.

To read about installing the API go to [here](Installing-the-API)