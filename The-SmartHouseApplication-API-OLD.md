The `SmartHouseApplication` class is the API for 3rd party application developers.

This wiki page is a guide for the application developers.

# The delivered product
The developers must deliver a .jar file of the application.
The .jar must contain a class that extends `SmartHouseApplication`.

# JavaFX
`SmartHouseApplication` extends `javafx.application.Application`. The developer can use all of the functionality of a regular JavaFX application.

Read more about writing a JavaFX Application here: [Writing a JavaFX Application](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/Writing-a-JavaFX-Application)

***

# The API functions
## Abstract functions
The developer **must** implement these functions

### onLoad
`public abstract void onLoad() throws OnLoadException;`

This function will run once when the application loads. loading is done only after the installation.

In here the developer should check if the system is connected to the correct sensors, in the correct locations, and subscribe to them. The developer should throw an `OnLoadException` if one of the sensors is not setup correctly.

For example:
```
    @Override public void onLoad() throws OnLoadException {
        
        // find the IDs of the 'iSOS' sensors: 
        final List<String> ids = super.inquireAbout("iSOS");
        
        // if no IDs were found, throw an exception:
        if (ids.isEmpty())
            throw new OnLoadException(ErrorCode.SENSOR_COM_NAME_NOT_FOUND);

        // IDs exist, take one of them:
        final String sensorId = ids.get(0);
        
        // try to subscribe to the selected sensor:        
        try {
            subscribeToSensor(sensorId, SosSensor.class, sosSensor -> {
                
                // if the sos button was pressed, send an alert email:
                if (sosSensor.isPressed())
                    sendAlert("ATTENTION SOS: Client is requesting help.", EmergencyLevel.EMAIL_EMERGENCY_CONTACT);
                
            });
            
        } catch (final SensorNotFoundException ¢) {
            // if the sensor was not found, throw an exception:
            throw new OnLoadException(ErrorCode.SENSOR_ID_NOT_FOUND, ¢.getMessage());
        }
    }
```
note that `SosSensor` is a sensor's data class, that is defined by the developer, and will be explained later.

### getApplicationName
`public abstract String getApplicationName();`

This function should return the name of the application as a String.

For example:
```
    @Override public String getApplicationName() {
        return "SOS Application";
    }
```

### getRootNode
`public abstract Node getRootNode();`

This function returns a `javafx.scene.Node` that will be used as the appliaction's GUI.

For example:
```
    @Override public Node getRootNode() {
        try {
            // create the javafx.fxml.FXMLLoader:
            final FXMLLoader fxmlLoader = new FXMLLoader(getClass().getResource("sos_app_ui.fxml"));
            
            // load UI:
            final Parent $ = fxmlLoader.load();
            
            // save a reference to the controller:
            sosController = fxmlLoader.getController();
            
            // return the UI Node
            return $;
            
        } catch (final IOException ¢) {
            ¢.printStackTrace();
        }
        return null;
    }
```

## Service functions
The developer should use these functions to get services from the system

### inquireAbout
`public List<String> inquireAbout(final String sensorCommercialName);`

Ask for the list of sensorIds registered by a specific commercial name.
The function returns a list of IDs of those sensors in the system. They can be used in any `sensorId` field in any method.

For example:
```
    final List<String> ids = super.inquireAbout("iSOS");
        if (ids.isEmpty())
            throw new OnLoadException(ErrorCode.SENSOR_COM_NAME_NOT_FOUND);
```

### subscribeToSensor
`public final <T extends SensorData> void subscribeToSensor(final String sensorId, final Class<T> sensorClass, final Consumer<T> functionToRun) throws SensorNotFoundException;`

Subscription of a function to a sensor is done with its ID, and the class that represent the sensor ([The sensor's Data Class](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#defining-the-sensors-data-class))

Allows registration to a sensor. On update, the data will be given to the consumer for farther processing.
`functionToRun` is a consumer that will receive an object that extends `SensorData`, initialized with the newest data from the sensor. This consumer will be called when the sensor updates the database.

### subscribeToSensor - with time polling
`public final <T extends SensorData> void subscribeToSensor(final String sensorId, final LocalTime t, final Class<T> sensorClass, final Consumer<T> functionToRun, final Boolean repeat);`

Allows registration to a sensor. On time `t`, the consumer will be called. If `repeat` is set to true, the polling will continue more than once.

### receiveLastEntries
`public final <T extends SensorData> List<T> receiveLastEntries(final String sensorId, final Class<T> sensorClass, final int numOfEntries) throws SensorNotFoundException;`

Request for the latest k entries of data received by a sensor.

### receiveLastEntry
`public final <T extends SensorData> T receiveLastEntry(final String sensorId, final Class<T> sensorClass) throws SensorNotFoundException;`

Request the latest data received by the sensor in the system.

### sendAlert
`public final void sendAlert(final String message, final EmergencyLevel eLevel);`

Report an abnormality in the expected schedule. The system will contact the needed personal, according to the urgency level.

`message` - Specify the abnormality, will be presented to the contacted personal.

`eLevel` - The level of personnel needed in the situation.

## Exceptions
### OnLoadException 
`public class OnLoadException extends Exception`

Throw these exceptions from the `OnLoad` function if needed.

Initialize with one of the following `OnLoadException.ErrorCode`:
```
SENSOR_COM_NAME_NOT_FOUND,
SENSOR_NOT_FOUND_IN_LOCATION,
SENSOR_ID_NOT_FOUND;
```

### SensorNotFoundException
`public class SensorNotFoundException extends Exception`

Thrown by system services that require a sensor ID, if the ID was not found in the database.

***

# Sensors
Each sensor type is given a commercial name. The system can connect to several sensors with the same commercial name. The developer can differentiate between them by their IDs.

### Defining the sensor's data class
- The developer should define a class for each sensor that he uses. 
- The class's fields are defined by the sensor's manufacturers.
- Each of these classes should extend `SensorData`
For example:
```
class SosSensor extends SensorData {
    private boolean pressed;

    boolean isPressed() {
        return pressed;
    }
}
```

### Initializing the connection with the sensors
The developer should implement the `onLoad` function from `SmartHouseApplication`.

In this function he should subscribe to all of the sensors that he will use throughout his application.

#### Receiving the sensors IDs
Look at [`inquireAbout`](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#inquireabout)

### Subscribing to a sensor
#### On change
Look at [`subscribeToSensor`](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#subscribetosensor)

#### On time
Look at [`subscribeToSensor` - with time polling](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#subscribetosensor---with-time-polling)

### Reading data from sensors without listeners
There are several ways to receive data from a sensor:
- [`receiveLastEntries`](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#receivelastentries)
- [`receiveveLastEntry`](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#receivelastentry)

## Alerts
### Send alerts to contact members
Look at [`sendAlert`](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#sendalert)