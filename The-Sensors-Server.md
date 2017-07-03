The system acts as a server that is always responsive and ready to handle new connections from sensors (they are the “clients”). Each time a new connections is opened, a thread is created which handles the communication with the relevant sensor.

The sensors server is actually runs 3 servers:
- UDP server over port 40,001 - responsible for answering any ARP requests in the sub-net, allowing sensors to dynamically learn the house address on startup.
- TCP server over port 40,001 - handles any new incoming connections of sensors requesting to send information on their observed state. Responsible to creating a worker thread responsible for communication with the connecting sensor (the thread is always responsive to incoming messages).
- TCP server over port 40,002 - handles any new incoming connections of sensors requesting to receive information from the system. Responsible to creating a worker thread responsible for communication any instruction back to the sensor who initiated the connection.

Notice that the 2 TCP servers allow any sensor to have 2 streams connection to the house, when one stream is used as "output" stream (sensor sends data) and one as an "input" stream (sensor receives instructions)

The working thread in both TCP servers are responsible of subscribing into the system paths and in fact integrate the 2 parts: stand alone sensors with system and it's filesystem and message dispatching mechanism.