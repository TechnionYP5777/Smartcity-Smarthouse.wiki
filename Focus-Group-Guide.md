#### setting an app developer project
1. Create a java project.
2. Right click it in the package explorer, choose: conifgure > convert to maven project.
3. After setting up your project pom, you can add the system. Download the system jar from the latest [release](https://github.com/TechnionYP5777/Smartcity-Smarthouse/releases) (the `System-1.01-jar-with-dependencies.jar` file). Save the file in a /libs directory in the project, and add to the pom the following:

```xml
  <dependencies>
		<!-- other dpendencies -->
		<dependency>
			<groupId>Technion</groupId>
			<artifactId>System</artifactId>
			<version>1.01</version>
			<scope>system</scope>
			<systemPath>${basedir}/libs/System-1.01-jar-with-dependencies.jar</systemPath>
		</dependency>
	</dependencies>
```
#### controller code (you dont need to write the gui!
https://drive.google.com/open?id=0B9O0osaF9ThoQ25PeGlmR05fRmM
