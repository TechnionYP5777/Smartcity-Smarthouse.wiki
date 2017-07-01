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

#### `SensorApi`


### `FILE_SYSTEM_SERVICE`
### `ALERTS_SERVICE`
### `EMAIL_SERVICE`
### `PHONE_SERVICE`
### `SMS_SERVICE`
