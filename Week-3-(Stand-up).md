<sub>Meeting Date: 03.04.17     Author: Elia Traore</sub><br>
### Accomplishments
* Ron - 
    - Researched about logging. Considered spartan's version and writing our own, concluded using `Log4j` is the best option
    - Researched and Refactored the project to use services (over the old API)
    - Researched maven and re-organizing the project. Tested on a dummy project
* Elia - 
    - Implemented interactive sensors (from the system and applications perspective) with Yarden.
    - Increased coverage by writing tests for the applications API (i.e. the `SensorService`).
    - Found a deadlock bug in the system server implementation
* Alex - 
    - Finished learning about android development, and traversal between screens in android apps
    - Developed The main screen of the applications
* **Inbal** - 
    - Learned about working with `ParseServer` and serevers in general
    - Configured the dashboard in Heroku to simplify data management
    - Implemented basic communication and data-update of the server - buggy, under development at the moment.
* Yarden - 
    - Researched code coverage and succesfully found a method to exclude specific files from the % calculations
    - Implemented interactive sensors (from the sensors perspective) with Elia.
    - Increased code coverage (this was before issue #135 was opened, so the commits are undocumented issue-wise)
    - Wrote a wiki page about [coding standards](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/Coding-Standard)
* Roy - 
    - Wrote last week's meetings wiki pages, and the [testing wiki page](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/Testing-Conventions)
    - Started writing GUI tests - currently unable to run multiple tests at the same time, due to socket related problems
    - Opened 2 issues about use cases to be checked using GUI testing tools

### Dates
* Due to Passover, all of the meetings next week are cancelled.
* 19.3 12:30 - Presenting our project presentation to Tanya (since 24-25.4 are dedicated to the course's projects presentations)

#### misc. 
   -  The project presentation 
        - will include introduction of the project and it's capabilities, and our intentions regarding expanding the project this semester (it's all about the **WOW** factor) 
        - will **not** include a live demo.
   - The "legal"/commanded structure for a commit message was introduced (see [the coding standard wiki](https://github.com/TechnionYP5777/Smartcity-Smarthouse/wiki/Coding-Standard#commits-content--structure) for more)

### Plans for next week
* Prepare a presentation complying with the insturctions above
* Research about server on cloud possiblities and implement the prefered method (Elia)
* Re-organize the project in a maven-logical way (Ron)
* Continue working -
    - Connect the android app to the cloud and finish it (Alex)
    - Hopefully solve issues related to GUI testing (Roy)
    - Hopefully solve issues related to communication with the server (Inbal)
  #### Tanya Requests
    * Open issues about - 
        - Integrating `log4j` into existing code
        - Refactoring the project to use services (even if its an open-and-shut issue)
        - Testing the interactive sensors
    * Write a wiki about the correct way to exclude files from code-coverage calculations (Yarden)
