OSPF 

* OSPF is a link-state routing protocol.
* each router maintains a database describing the Autonomous System's topology.  This
  database is referred to as the link-state database
* The router distributes its local state throughout the Autonomous System by flooding.
* From the link-state database, each router constructs a tree of shortest paths with itself as root.  
* This shortest-path tree gives the route to each destination in the Autonomous System.
* Externally derived routing information appears on the tree as leaves.
* 
  
