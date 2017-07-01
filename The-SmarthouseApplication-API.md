The **SmarthouseApplication** API is your interface to communicate with the Smarthouse system.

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

## The abstract functions
### onLoad
### getApplicationName
This function should return the name of your application as a String.

For example:
```java
    @Override public String getApplicationName() {
        return "SOS Application";
    }
```

## The launch function
## Get the AppBuilder
## Get a system service
## Save and load application's data
