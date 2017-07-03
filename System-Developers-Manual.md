<img src="https://user-images.githubusercontent.com/15971916/27732577-9df6bf5c-5d9a-11e7-8502-64036abb729b.png" align="right">

Hello programmer, welcome to our family!

Here we will go over some guidelines to help you start working with the Smarthouse system's source code.

#### Table of Content
- [Joining the Project](#joining-the-project)
- [Starting the System](#starting-the-system)
- [Persistence Storage](#persistence-storage)
- [Widgets](#widgets)
- [User / Developer Mode](#user---developer-mode)
  * [User mode](#user-mode)
  * [Developer mode](#developer-mode)
- [Coding Conventions](#coding-conventions)
- [Logger](#logger)
- [future development directions](#future-development-directions)

---

### Joining the Project
First, you should [clone](https://github.com/TechnionYP5777/Smartcity-Smarthouse.git) the project.
Then, import it to your <abbr title="Integrated development environment">IDE</abbr> with [<abbr title="Apache Maven is a software project management and comprehension tool">Maven</abbr>](https://maven.apache.org/). 

That is it! now you can start coding.

### Starting the System
The system's main class is `system_presenter.SystemPresenter`. A factory for this class is provided: `system_presenter.SystemPresenterFactory`. With the factory you can start the system with different configurations.

For now, the main function that creates the system can be found in the `smarthouse.Entry` class:
```java
public static void main(final String[] args) {
    final SystemPresenter p = new SystemPresenterFactory()
                        .setUseCloudServer(false) // false for now, because there is only one instance of the cloud server
                        .enableLocalDatabase(true).build();
}
```

### Persistence Storage
Read more about the persistence storage on the local machine and on the cloud [here](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/Persistence-Storage:-Locally-and-on-the-Cloud).

### Widgets 
You can extend our widgets collection by following the steps below - 
1. Implement a class that `extends BasicWidget`, override methods:
     - `getTitle()`
     - `update(final Double value, final String key)` and/or `update(final Object value, final String key)`
2. Extend `enum WidgetType` and add the new widget type.

Look into package `system.dashboard`, `system.dashboard.widget` for specific examples.

### User / Developer Mode
The house can run in 2 modes: _User_ and _Developer_. You can chose the mode with the `system_presenter.SystemPresenterFactory`, or allow a mode_selection_popup to appear:

#### User mode
![user_mode](https://user-images.githubusercontent.com/15971916/27774724-01bf4412-5fa0-11e7-980d-fcc4e4305fdc.gif)

#### Developer mode
![dev_mode](https://user-images.githubusercontent.com/15971916/27774727-11e5e9c2-5fa0-11e7-9b43-7e3f294f3c98.gif)

### Coding Conventions
Read our coding conventions in the following sections:
- [Coding Standard](Coding-Standard)
- [Testing Conventions](Testing-Conventions)

### Logger
When running the system, a new `Logs` folder will be created with log files created during the run-time.

### future development directions
- features extending the existing system
     - adding widgets
     - adding services
     - extend the `AppBuilder`: add regions or more intricate mechanizems 
- features going in new directions
     - migrating from javafx to different GUI library
     - optimize real-time preformance
     - develop an app store
     - develop a sensors catalog
     - develop a mobile application to communicate with the house