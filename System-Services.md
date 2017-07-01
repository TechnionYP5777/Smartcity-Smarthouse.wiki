<img src="https://user-images.githubusercontent.com/15971916/27718552-4a7b3bb8-5d55-11e7-8304-85d95feff6ab.png" align="right">

The Smarthouse system offers developers various services that will allow the developer's application to connect to sensors, send alerts, and more.

In order to use a service, call the function [`getService`](The-SmarthouseApplication-API#get-a-system-service) from the [`SmarthouseApplication`](The-SmarthouseApplication-API) class.

The system offers the following services:
- [**`SENSORS_SERVICE`**](#sensors_service)
- [**`FILE_SYSTEM_SERVICE`**](#file_system_service)
- [**`ALERTS_SERVICE`**](#alerts_service)
- [**`EMAIL_SERVICE`**](#email_service)
- [**`PHONE_SERVICE`**](#phone_service)
- [**`SMS_SERVICE`**](#sms_service)
---
### `SENSORS_SERVICE`
#### `SensorsService`
`getService(ServiceType.SENSORS_SERVICE)` returns a `SensorsService` object:
```java
public final class SensorsService extends Service {
    public <T extends SensorData> SensorApi<T> getSensor(final String commercialName, final Class<T> sensorDataClass, final String sensorAlias);
    public <T extends SensorData> SensorApi<T> getSensor(final String commercialName, final Class<T> sensorDataClass);
    public List<String> getCommercialNames();
}
```
This service allows the developer to get an sensor handler API object, called `SensorApi`.

Sensors have a commercial name that was defined by the sensor's manufacturer. For example: _iSos_, _iVitals_, _SuperStove_, and etc.
<br/>
When calling for a `SensorApi`, you must specify a commercial name that will be bind the API to an actual sensor.

Sensors also have an alias name, like: _Jane's Vitals Watch_, _Bob's SmartTV_, _Alice's Toster_, and etc.
<br/>
The alias is given by the sensor's owner. It can be configured on the sensor's hardware, and send to the Smarthouse when the sensor connects to it.
<br/>
When calling for a `SensorApi`
#### `sensorDataClass`
#### `SensorApi`


### `FILE_SYSTEM_SERVICE`
### `ALERTS_SERVICE`
### `EMAIL_SERVICE`
### `PHONE_SERVICE`
### `SMS_SERVICE`
