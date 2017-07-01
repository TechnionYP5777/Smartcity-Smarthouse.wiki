##  Saving the smarthouse system's information
<img src="https://user-images.githubusercontent.com/15971916/27765881-282833b8-5ec7-11e7-8693-ee9cc974f0e6.png" align="right"/>

In order to ensure persistence of the smarthouse system, two methods were pursued and implemented. You may use each one separately, or combine them, as you'd like. All the required classes can be found in the `system.database` package of the `System` module.

### Saving on the server
As we used the Parse server, you may find in the `system.database.cloud_server` all the needed classes in order to communicate with the server. The interface `DatabaseAPI` is defining the methods which can be used to save all data (from any data path) on, remove it, query it, and generally manage it, on the Parse server.

The class `DatabaseManager` is implementing the talked-above interface and can be used, for your convenience. Throughout the system, the saving to the database can be enabled using the method `enableCloudServer(true)` call, of the `SystemPresenterFactory`, or disabled sending `false` as argument. All the `DatabaseManager` methods which are relevant are called when needed already and uses the `ServerManager`'s method to make the actual accesses to the Parse server.

### Saving Locally
Another option to save the smarthouse system's information is to save it locally- to a file on your file-system (named SmarthouseDb.data). It is all ready to use - the method `enableLocalDatabase(true)` of `SystemPresenterFactory` will enable the local saving, while sending `false` as argument, will disable it. The relevant class to this matter is `LocalSaver` under `system.database.local_cache`. In this class you may see the actual implementation of the local saving management methods.

