<sub>Meeting Date: 18.06.17     Author: Elia Traore</sub><br>

In this meeting we,
- Discussed the code-related issues that need to be finished when Milestone Guinea-pig is done, and what have been done so far:
    - Roy - 
        - Sensor mapping GUI
        - Sensor Simulator GUI (local, not completed yet)
    - Elia - 
        - Dashboard as a core - GUI and back-end allowing adding widgets from code
        - Widget region in the applications API
        - Sensor's simulator back-end: generic sensor & a simulator managing them.
    - Ron - 
        - Add aliases to sensors (and update the relevant sensors implementations and system)
        - Finalized the Applications GUI API
        - Extended the system GUI: added notification center & drag and drop installation
        - Error handling system (with Yarden)
    - Yarden - 
        - Error handling system (with Ron)
        - Operation modes (popup, tabs, descriptions & themes).
        - Reorganization of the user information tab
   - Inbal - hiatus
- Opened issues for any additional tasks that need to be implemented within the milestone: 
    - adding try to recover option to our report-failures system [#206](https://github.com/TechnionYP5777/Smartcity-Smarthouse/issues/206)
    - persistence house mapping [#207](https://github.com/TechnionYP5777/Smartcity-Smarthouse/issues/207)
- Re-distributed the remaining issues considering Ron's hiatus next week, and Inbal's return.
- Verbally integrated the sensors' simulator front and back end, and worked out final points of data flow between the model and the view