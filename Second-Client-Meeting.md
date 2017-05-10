<sub>Meeting Date: 10.05.17     Author: Inbal Zukerman</sub><br>

> **_Our highest priority is to satisfy the customer through early and continuous delivery of valuable software._**


As we all remember from the agile development manifesto, implementing the features by the client's requirements is our main goal.


#### The requested feature

Simple to use, visualized streams of information received from the different sensors in the house. The main idea is to develop a dashboard which will allow approachable and convenient way to suspect a large amount of information.

This feature will be using the new communication protocol which was discussed in the previous meeting - it will allow the user to "zoom in" or "zoom out" on the existing data; meaning- to focus on any part of the "hierarchy" of the information. 
For example: Referring to the next messages - 
* `billing.water.read.3`
* `billing.electricity.read.5`
* `billing.water.write.7`

The information can be suspected in the following "levels":
1. billing (all the messages)
2. water (first and third messages)
3. electricity (second message)

Our dashboard will present this data in any level the user would choose.



***
####
####
####


Some motivation: 😄 
![](http://atlassianblog.wpengine.com/devtools/fisheye-source-crucible-code-review-dashboard.png)