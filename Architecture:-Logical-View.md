# Logical View

The logical architecture primarily supports the functional requirements—what the system should provide in
terms of services to its users. This is obtained by using the many many Interfaces that Android offers to us to implement and help us solve the problem at hand. Google Maps API offers a wide array of methods that help us get the location, show the map, route and broadcast each users location globally. The system is decomposed into a set of key abstractions, taken (mostly) from the problem domain, like the HistoryFragment class that allows us to send the user all the orders they have made and its in the form of objects or object classes. It shows the communication and dependencies of these classes as other objects and they do work for others as no mistakes can be made on who calls who.

[[https://github.com/thandomy/foodie/blob/master/Logic2.png]]
 
