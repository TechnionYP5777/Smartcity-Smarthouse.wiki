<img src="https://user-images.githubusercontent.com/15971916/27718552-4a7b3bb8-5d55-11e7-8304-85d95feff6ab.png" align="right">

Welcome developer!
<br/>
From here you can navigate to the relevant sections in the wiki that will explain to you how to build your own application.

## Installing the API
Before getting started, you need to install the API...

Download [System-1.01-jar-with-dependencies.jar](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01/System-1.01-jar-with-dependencies.jar), and add it as a dependency to your java project.

Now you can create a class that extends `il.ac.technion.cs.smarthouse.developers_api.SmarthouseApplication`.

For example, create the following class and run it:
```java
import il.ac.technion.cs.smarthouse.developers_api.SmarthouseApplication;

public class TestApp extends SmarthouseApplication {
    public static void main(String[] args) throws Exception {
        launch(null, false);
    }

    @Override
    public String getApplicationName() { return "TEST"; }

    @Override
    public void onLoad() throws Exception {}
}

```

The Smarthouse should now start in developer mode:

<div align="center">
<img title="The Smarthouse Developer Mode" src="https://user-images.githubusercontent.com/15971916/27765810-0e2ccf66-5ec5-11e7-990f-298e72b1408c.PNG">
</div>

If you don't know how to add a dependency to a Jar file in eclipse, watch [this](https://www.youtube.com/watch?v=oM-kii63bg8)

## Using the API
Our API will allow you to design and control your application. It provides 2 interfaces: one with the Smarthouse system, and another with the application's user.

In the following sections you will learn how to use our API in order to build your own application.

- [The SmarthouseApplication API](The-SmarthouseApplication-API)
- [System Services](System-Services)
- [Building the Application's GUI with the AppBuilder](AppBuilder's-GUI-API)
- [Testing Your Application](Testing-the-Application)

## The Sensor's Simulator
We develop't a simulating tool for you to test your applications integration with the system from the comfort of your own workstation!
There is no need to run an actual sensor for testing. with our Developer Sensor Simulator you can create and configure sensors and have them stream messages with fields and ranges you configure and manipulate. 
### Simulating Through Code
TODO: Elia
### Simulating Through GUI
through the GUI you can create new sensors, clone sensors and give them a new alias and connect them to the system while generating traffic to simulate the actual function of the sensor.
#### Adding a new sensor
you click the add a new sensor button and config the fields:

![addsensor](https://user-images.githubusercontent.com/23057062/27766382-8b60479a-5ed6-11e7-8111-abf5b2c5fbad.gif)

you can create a new clone of a sensor by clicking the clone button

![clonesensor](https://user-images.githubusercontent.com/23057062/27766353-dafb622c-5ed5-11e7-8bcc-6a7cd06b295c.gif)

and start streaming messages by clicking the message button

![startstream](https://user-images.githubusercontent.com/23057062/27766361-16693208-5ed6-11e7-952e-b53111818d8f.gif)

and deleting sensors by clicking the re x button (no gif here its pretty straight froward) 
## The delivered product
The developers must deliver a `.jar` file of the application.
The `.jar` must contain one class that extends `SmarthouseApplication`.
