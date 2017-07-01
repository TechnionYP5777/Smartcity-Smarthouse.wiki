<img src="https://user-images.githubusercontent.com/15971916/27762369-6ca91d2a-5e79-11e7-9904-e74f6bc45e1e.png" align="right">

<div align="justify">
The Smathouse system is an <abbr title="In computer programming, event-driven programming is a programming paradigm in which the flow of the program is determined by events">event-driven system</abbr>. 
The <b>File System</b> is the event-system's core. It acts both as a data storage, and also as an event dispatcher.
Messages are sent to the File System, get stored there, and get dispatched through the system.
Event handlers that have subscribed to the File System, will be notified when a path in the File System has been updated.
</div>

### The File System's Structure and Paths
<div align="justify">
The File System is a hierarchical tree structure. Each node in the tree has a name, and contains data and a list of event handlers (Consumer functions).


</div>

### Special Uses within the Smarthouse

