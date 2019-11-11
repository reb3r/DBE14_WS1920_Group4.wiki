Project Idea:
* Newsfeed like Facebook
* Topics are created. Topics consists of 0...n messages
* Clients can subscribe to topics: Then they get new messages pushed
* More than one client must get the same updates
* Architectural style is server-less
* Every topic is managed by one "leader". This leader is responsible to manage message flow
* The leader is elected by all clients participating in the network
* If the leader crashes, the client reelect a new leader for the topic
* There should be snapshots for the consistency of the state (?)
* Programming language is Java
* The network should be able to be spread over a physical network. Do not let run the client (JVMs) on the same machine.
