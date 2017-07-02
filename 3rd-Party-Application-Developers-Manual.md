<img src="https://user-images.githubusercontent.com/15971916/27718552-4a7b3bb8-5d55-11e7-8304-85d95feff6ab.png" align="right">

Welcome developer!
<br/>
From here you can navigate to the relevant sections in the wiki that will explain to you how to build your own application.

## The Developer API
The API allows you to:
- Easily create GUI for the application, that can be loaded directly into the house
- Communicate with a sensor connected to the system:
   - Receive the information the sensor observed in the environment <br>
      (e.g. be notified by a stove sensor on the current temperature of the stove)
   - Instruct the sensor  <br>
      (e.g. tell the stove sensor to turn the stove off)

Instructions on how to install the API and add it to your project are available [here](Installing-the-API)

### Using the API
A standard Smarthouse application developement is comprised of 4 main components:  
#### Inheriting from `class SmarthouseApplication`
Your application must have a class inheriting from `class SmarthouseApplication` in order to allow the Smarthouse to load it. [Read here](The-SmarthouseApplication-API) to learn which methods are available in the class and how are you expected to implement any abstract methods there.
#### Communicating with Services
Services provide various functionalities - alerts sending, sensor managing (receiving information, sending instructions) and more. [Read here](System-Services) to learn about the services available at the moment along with usage examples.  
#### Designing the GUI with the `class AppBuilder`
You can easily generate GUI with through our javafx abstraction class, `AppBuilder`. [Read here](AppBuilder's-GUI-API) to learn how to add various GUI elements to your application and update the contents of those elements.
#### Testing your application
You can set up the system and use real sensors to verify the correctness of you application, but it might be time consuming and hard to control. Moreover, if you're an independent application developer you might even not have a physical sensor available.

Because of those reasons, we've created API allowing you to simulate sensors.
simulated sensors can be:
- Configured to send messages identical to those the real sensors will send
- Run from a separate computer (in the same sub-net as the running Smarthouse instance) 

[Read here](Sensors-Simulator) to learn how to configure a sensors simulator - adding sensors, controling sent message, emulating instructions processing. <br>
[Read here](Sensors-Simulator-GUI) about the the simulator GUI and it's various functionalities. <br>
[Read here](Testing-the-Application) to learn how to run your application in developer mode with a simulator you defined. <br>

## Deploying Your Application
In order to run your application on a smarthouse, you must produce a `.jar` file that contains a class that extends the `class SmarthouseApplication`.

