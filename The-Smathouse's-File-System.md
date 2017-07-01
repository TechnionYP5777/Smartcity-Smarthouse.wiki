<img src="https://user-images.githubusercontent.com/15971916/27762369-6ca91d2a-5e79-11e7-9904-e74f6bc45e1e.png" align="right">

<div align="justify">
The Smathouse system is an <abbr title="In computer programming, event-driven programming is a programming paradigm in which the flow of the program is determined by events">event-driven system</abbr>. 
The <b>File System</b> is the event-system's core. It acts both as a data storage, and also as an event dispatcher.
Messages are sent to the File System, get stored there, and get dispatched through the system.
Event handlers that have subscribed to the File System, will be notified when a path in the File System has been updated.
</div>

### The File System's Structure and Paths
The File System has a hierarchical tree structure. Each node in the tree has a name, and contains data and a list of event handlers (Consumer functions).

Accessing nodes in the File System is done via a string path, like: `stove.is_on`, `billing.water`, and etc.

Event handlers subscribe on any path. When a new data is sent on that path, an event will be fired to all subscribers. For example, if an event handler subscribes on the path: `system.internals`, they will be notified when ever new data is sent on that branch (paths of the form: `system.internals.*`).

### Special Uses within the Smarthouse
<img src="https://user-images.githubusercontent.com/15971916/27763838-11928e1a-5e94-11e7-973a-f01303ea9af8.png" 
title="The File System view can be seen on the right panel in the developer mode" align="right"/>

