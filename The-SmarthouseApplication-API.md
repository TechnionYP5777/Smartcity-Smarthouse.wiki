<img src="https://user-images.githubusercontent.com/15971916/27718552-4a7b3bb8-5d55-11e7-8304-85d95feff6ab.png" align="right">

The **SmarthouseApplication** API is your interface to communicate with the Smarthouse system - It makes your app loadable from the system, and defines what will happen as it's loaded on.

When creating your application, you must have one class that extends `SmarthouseApplication`:
```java
public abstract class SmarthouseApplication {
    protected static void launch(final SensorsSimulator simluator, final Boolean showSimulatorGui) throws Exception;

    public abstract void onLoad() throws Exception;
    public abstract String getApplicationName();

    protected AppBuilder getAppBuilder();
    protected <T extends Service> T getService(final ServiceType $);
	
    protected final void saveApplicationData(final Object data, final String... path);
    protected final <T> T readApplicationData(final String... path);
}
```

# Important Methods
## Abstract Methods
### onLoad
This function will run once, when the application loads.

In here you should determine the design of the application's GUI with the [`AppBuilder`](#get-the-appbuilder). 
<br/>
Here you can ask the system for various [services](#get-a-system-service), and use them to connect to sensors, send alerts and etc.

### getApplicationName
This function should return the name of your application as a String.

For example:
```java
@Override public String getApplicationName() {
    return "SOS Application";
}
```
## Given API methods
### launch
The launch method loads the system in developer mode, and can possibly load a given simulator and communicate with its simulated sensors. This method is intended mainly to help you do live tests.

The launch parameters determine if a simulator will be run, and if that simulator will present it's GUI.
- If you want to run a simulator, call `launch(simulator, i_want_gui)` (`i_want_gui` is a flag determining if to present a GUI or not).
- If you're not interested in running a simulator, call `launch(null,false)`

Example main:
```java
public static void main(String[] args) throws Exception {
    launch(simulator, true);
}
```
To learn more about how to use to test your application, go to [here](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/3rd-Party-Application-Developers-Manual#testing-your-application).

### getAppBuilder
With this object you can design the application's GUI.
<br/>
Essentially this is a fun wrapper to <abbr title="a software platform for creating and delivering desktop applications">JavaFX</abbr> that gives a unified look to all of the applications in the system.
But if you really want, you can still use <abbr title="a software platform for creating and delivering desktop applications">JavaFX</abbr>.

For more information go to [here](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/AppBuilder's-GUI-API).

### getService
With the `getService` function you can ask the system for various services that will allow you to connect to sensors, send alerts, and more.

For more information go to [here](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/System-Services).

### saveApplicationData
store data on the house's storage - saves `data` on the [Smathouse's File System](The-Smathouse's-File-System) for persistent keeping. The data will be stored on the given File System path.
### readApplicationData
read data from the house's storage - read your saved data from the [File System](The-Smathouse's-File-System). The data from the given path will be returned. If no data was present on that path, `null` will be returned.

# Basic Example
You can create the following class and run its main method:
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
