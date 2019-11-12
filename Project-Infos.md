Project Idea:
* Newsfeed like Facebook
* Topics are created. Topics consists of 0...n messages
* Clients can subscribe to topics: Then they get new messages pushed
* More than one client must get the same updates
* Architectural style is server-less (Peer to Peer Pattern)
* Every topic is managed by one "leader". This leader is responsible to manage message flow
* The leader is elected by all clients participating in the network
* If the leader crashes, the client reelect a new leader for the topic
* There should be snapshots for the consistency of the state (?)
* Programming language is Java
* The network should be able to be spread over a physical network. Do not let run the client (JVMs) on the same machine.


Challenges:

* Which Gui needed? (CLI, Swing or Webapp?): Not an requirement. But UI helps to impress ;-)
* Election of new Leader (init, creating a new Topic)
* Election of new leader in case of failure
* New Message from Topic Leader
* New Message from any Client (subcribed a topic)
* Distribution of Message from Leader to Subcribers
* Subscribe to Topic
* Unsubscribe to Topic
* Deletion of topic (through leader)
* Modify messages (through leader)
* Delete message (through leader)
* Modeling of classes Topic and Message (serializable)
* Make Java Multicast reliable 
* Ensure message causal ordering (using for example vector clocks)

References:
* https://www.baeldung.com/java-broadcast-multicast
* https://github.com/matteotiziano/multicast-chat
* https://github.com/shwetayakkali/Distributed-System-Algorithms-Implementation
