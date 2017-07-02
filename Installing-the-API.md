Before getting started, you need to install the API

1. Download [`System-1.01-jar-with-dependencies.jar`](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases/download/v1.01/System-1.01-jar-with-dependencies.jar), and add it as a dependency to your java project.

2. You can add a jar in Eclipse by right-clicking on the Project → Build Path → Configure Build Path. Under Libraries tab, click Add Jars or Add External JARs and give the Jar.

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
