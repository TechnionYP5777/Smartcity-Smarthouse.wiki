##  Saving the smarthouse system information
In order to ensure persistence of the smarthouse system, two methods were pursued and implemented. You may use each one separately, or combine them, as you'd like. All the required classes can be found in the `system.database` package of the `System` module.

### Saving on the server
As we used the Parse server, you may find in the `system.database.cloud_server` all the needed classes in order to communicate with the server. The interface `DatabaseAPI` is defining the methods which can be used to save all data (from any data path) on, remove it, query it, and generally manage it, on the Parse server.

The class `DatabaseManager` is implementing the talked-above interface and can be used, for your convenience. Throughout the system, the saving to the database can be enabled using the method `enableCloudServer(true)` call, of the `SystemPresenterFactory`, or disabled sending `false` as argument. All the `DatabaseManager` methods which are relevant are called when needed already and uses the `ServerManager`'s method to make the actual accesses to the Parse server.

### Saving Locally
TODO

