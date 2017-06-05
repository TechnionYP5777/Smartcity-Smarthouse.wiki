# Sensors Simulator

## Feature's Description:
The Sensors Simulator allows anyone to quickly define and add sensors to the house and locate them within the house.
In the future, the Sensors simulator will let you can cut down on development time by removing the need to simulate your sensors by yourself.
This feature is still under development, and at the moment it is a stand-alone not connected to the house (meaning, no real time updates available).

## Installation
You can easily download the runnable (jar) of the Sensors Simulator in the latest release ([Releases](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases)) from the `SensorsSimulator-1.01-jar-with-dependencies.jar` in the page.

## Basic Instructions
After running the Dashboard, you will automatically see the Sensor simulator itself, as a stand-alone GUI showing the bedroom of the house. You can change the viewed room using the tabs at the top.

### Adding Sensors:
In order to add a sensor, 
1. Click the `Edit` button.
2. Click on the image of the room, at the location where you want the sensor to be added.
3. Choose the sensor name an click `Ok`
4. Click the `Save` button to finish adding.

If you want to delete a sensor, click on it. In the opened menu on the bottom-left of the window there will be a delete button.

### Configuring Sensors:
Any sensor you've added to the simulator will appear on the list on the left, along with its location. 

In order to configure the sent data,
1. Click on the sensor in the list
2. add a field of data - choose a name and type at the bottom, and click `Save`. 

#### Sending data:
After you've configured the sensor's fields, you can simulate the sending of information to the system.

In order to send a message,
1. Click on the `Send Message` button.
2. Initialize the values of the fields, and click `Send`.

## Known Bugs
Since this is an under-development feature, there is a known bug - the simulator allows sending random messages within predetermined intervals of time and values (configuring this option can be done through the menu opened as a result of clicking the `Send Message` button). This feature is not working at the moment and will only send a single message.


