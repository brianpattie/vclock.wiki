This python script simulates the use of vector clocks in a distributed system.  The vector clock establishes an ordering between events with _happens-before_ relationships where every element of the vector clock time stamp of the first event will be less than or equal to the corresponding elements of the second event's time stamp.  This property does not hold for events that do not have a _happens-before_ relationship.

The nodes of the system are represented by threads which communicate with each other through message queues.  Each node is initialized with an list of events, of which there are 3 types:
1) Send events, which represent the _before_ half of a _happens-before_ relationship.  Nodes processing these events send a message with the event ID to the node that waits on that event.
2) Receive events, which are dependent on a send event, and must wait until they receive message with the event ID of their dependency.
3) Independent events, which serve only to increment the clock to simulate a unit of work being done.

Event lists are generated from CSV files, which follow the format below:

n,X     First line of input file, where X is the number of nodes to be simulated.

#,X     Start of each node's event list, where X is the node's ID, beginning with 0.

i,X     Independent Event, where int X is the event ID.

s,X,Y   Send Event, where X is the event ID, and Y is the node ID of the receiver.

r,X,Y   Receive Event, where X is the event ID, and Y is the event ID it must receive before continuing.

Each node maintains a vector clock which is implemented as a list of integers with 1 element for each node of the system.  The Vector Clock class implements two methods.
.inc() simply increments the clock element corresponding to the node it belongs to.
.merge(vclock) which merges two clocks together by taking the higher of the two values for each element of the lists, and performs an increment on the local clock.

Messages passed between threads contain only the event ID of the send event and a copy of the senders vector clock at the time of sending.  When a message is received, the receiver merges their clock with the clock in the message, even if the message does not contain the event ID it is waiting for.  Such messages are stored in a buffer that is checked each time the node enters a receive event.

3 test CSV files are included in the input folder.  The output of each test can be found in the _test_results_ folder.  The _happens-before_ relationships of each test are listed in the format:

\<first event id\> -> \<second event id\>