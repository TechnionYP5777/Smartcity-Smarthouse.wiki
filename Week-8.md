Discussed:
* The need to clarify the wiki pages of the project before the sprint-end presentation
* Dashboards - 
    * Structure: grid. You can set each square to be a different widget (choose graph type and info path)
    * Needs to:
        * Allow Initializing widget square through GUI & code
        * Save information on system shutdown (in order to show continuous information after loading)
        * Implement Dashboard as a core/service, providing API to other applications and the system
    * Decided: Elia will join Yarden in future dashboard related code.
* The implementation of the cloud migration so far, and the best design of the event system and the hierarchical-structured messages. Agreed on a specific scheme that better separates the dispatching functionalities from the rest of data-handling classes and methods.
    <img src="https://cloud.githubusercontent.com/assets/15971916/26300614/442aba5e-3ee7-11e7-9e57-53a815744f91.jpeg" width="700">
