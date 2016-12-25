
This page is still in development
***

The `SmartHouseApplication` class is the API for 3rd party application developers.

This wiki page is a guide for the application developers.

# The delivered product
The developers must deliver a .jar file of the application.
The .jar must contain a class that extends `SmartHouseApplication`.

# JavaFX
`SmartHouseApplication` extends `javafx.application.Application`. The developer can use all of the functionality of a regular JavaFX application.

Read more about writing a JavaFX Application here: [Writing a JavaFX Application](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/Writing-a-JavaFX-Application)

# The API functions
## Sensors
Each sensor type is given a commercial name ...

### Defining the sensor's data class
The developer should define a class for each sensor that he uses. 

The class's fields are defined by the sensor's manufacturers.

### Initializing the connection with the sensors
The developer should implement the `onLoad` function from `SmartHouseApplication`.

In this function he should subscribe to all of the sensors that he will use throughout his application.

#### Receiving the sensors IDs
????

### Subscribing to a sensor
Subscription of a function to a sensor is done by its ID, and the class that represents the sensor ([The sensor's Data Class](https://github.com/TechnionYP5777/SmartCity-Elderly-Support/wiki/The-SmartHouseApplication-API#defining-the-sensors-data-objects))

The following function will subscribe

`public <T> void subscribeToSensor(final String sensorId, final Class<T> sensorClass, final Consumer<T> functionToRun)`

### Reading data from sensors
There are several ways to get data from a sensor:
- `

#### Data change listeners
#### Pulling


## Alerts
### Send alerts to contact members