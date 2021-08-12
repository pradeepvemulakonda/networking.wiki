# Introduction

* OSPF is a link-state routing protocol.
* each router maintains a database describing the Autonomous System's topology.  This
  database is referred to as the link-state database
* The router distributes its local state throughout the Autonomous System by flooding.
* From the link-state database, each router constructs a tree of shortest paths with itself as root.  
* This shortest-path tree gives the route to each destination in the Autonomous System.
* Externally derived routing information appears on the tree as leaves.
* When several equal-cost routes to a destination exist, traffic is distributed equally among them.
* OSPF allows sets of networks to be grouped together.  Such a grouping is called an area.
* The topology of an area is hidden from the rest of the Autonomous System.  This information hiding enables a significant reduction in routing traffic.
* Also, routing within the area is determined only by the area's own topology, lending the area protection from bad routing data.
* An area is a generalization of an IP subnetted network.

## Routing OSPF

* Each route distributed by OSPF has a destination and mask.
* A packet is routed to the best (i.e., longest or most specific) match
* Host routes are considered to be subnets whose masks are "all ones" (0xffffffff).

## OSPF Authentication
* All OSPF protocol exchanges are authenticated
* Separate authentication schemes can be configured for each IP subnet.

## External Routing
* Externally derived routing data (e.g., routes learned from an Exterior Gateway Protocol such as BGP; see [Ref23]) is
  advertised throughout the Autonomous System.  
* This externally derived data is kept separate from the OSPF protocol's link state data.  
* Each external route can also be tagged by the advertising router, enabling the passing of additional
  information between routers on the boundary of the Autonomous System.
  
