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
  
### Definitions

_**Autonomous System**_

            A group of routers exchanging routing information via a
            common routing protocol.  Abbreviated as AS.

_**Router ID**_

            A 32-bit number assigned to each router running the OSPF
            protocol.  This number uniquely identifies the router within
            an Autonomous System.

_**Point-to-point networks**_

            A network that joins a single pair of routers.  A 56Kb
            serial line is an example of a point-to-point network.

_**Broadcast networks**_

            Networks supporting many (more than two) attached routers,
            together with the capability to address a single physical
            message to all of the attached routers (broadcast).
            Neighboring routers are discovered dynamically on these nets
            using OSPF's Hello Protocol. An ethernet is
            an example of a broadcast network.

_**Non-broadcast networks**_

            Networks supporting many (more than two) routers, but having
            no broadcast capability.  Neighboring routers are maintained
            on these nets using OSPF's Hello Protocol. On non-broadcast networks, OSPF protocol packets
            that are normally multicast need to be sent to each
            neighboring router, in turn.

_**NON Broadcast Modes:**_ 

            OSPF runs in one of two modes over non-broadcast networks.
            The first mode, called non-broadcast multi-access or NBMA,
            simulates the operation of OSPF on a broadcast network. The
            second mode, called Point-to-MultiPoint, treats the non-
            broadcast network as a collection of point-to-point links.
            Non-broadcast networks are referred to as NBMA networks or
            Point-to-MultiPoint networks, depending on OSPF's mode of
            operation over the network.

_**Interface**_ 

            An interface is sometimes also referred to as a link.

_**Neighboring routers**_
            
            Two routers that have interfaces to a common network.

_**Adjacency**_

            A relationship formed between selected neighboring routers
            for the purpose of exchanging routing information.  Not
            every pair of neighboring routers become adjacent.

_**Link state advertisement**_(LSA)

            Unit of data describing the local state of a router or
            network. For a router, this includes the state of the
            router's interfaces and adjacencies.  

            Each link state advertisement is flooded throughout the routing domain. 
            The collected link state advertisements of all routers and networks forms the protocol's 
            link state database.

_**Hello Protocol**_

            The part of the OSPF protocol used to establish and maintain
            neighbor relationships.  On broadcast networks the Hello
            Protocol can also dynamically discover neighboring routers.

_**Designated Router**_

            Each broadcast and NBMA network that has at least two
            attached routers has a Designated Router.
            The Designated Router is elected by the Hello Protocol.
         

## OSPD: Routers and Network   

*  A transit network is represented by a graph vertex having both incoming and outgoing edges. 
   A stub network's vertex has only incoming edges.

***

                                                  **FROM**

                                           *      |RT1|RT2|
                +---+Ia    +---+           *   ------------
                |RT1|------|RT2|           T   RT1|   | X |
                +---+    Ib+---+           O   RT2| X |   |
                                           *    Ia|   | X |
                                           *    Ib| X |   |

                     Physical point-to-point networks

***

                                       **FROM**
                      +---+                *
                      |RT7|                *      |RT7| N3|
                      +---+                T   ------------
                        |                  O   RT7|   |   |
            +----------------------+       *    N3| X |   |
                       N3                  *

                              Stub networks

***


                                                  **FROM**
                +---+      +---+
                |RT3|      |RT4|              |RT3|RT4|RT5|RT6|N2 |
                +---+      +---+        *  ------------------------
                  |    N2    |          *  RT3|   |   |   |   | X |
            +----------------------+    T  RT4|   |   |   |   | X |
                  |          |          O  RT5|   |   |   |   | X |
                +---+      +---+        *  RT6|   |   |   |   | X |
                |RT5|      |RT6|        *   N2| X | X | X | X |   |
                +---+      +---+

                          Broadcast or NBMA networks

>> The network mask for a host route is always 0xffffffff, which indicates the presence of a single node.

## Representation of non-broadcast networks

* OSPF can run over non-broadcast networks in one of two modes: NBMA or Point-to-MultiPoint

NBMA: 
  - In NBMA mode, OSPF emulates operation over a broadcast network: 
  - a Designated Router is elected for the NBMA network, and the Designated Router originates an LSA for the network. 
  - it requires all routers attached to the NBMA network to be able to communicate directly.

Point-to-MultiPoint mode:
  - OSPF treats all router-to-router connections over the non-broadcast network as if they were point-to-point links.
  - No Designated Router is elected for the network, nor is there an LSA generated for the network. 
    In fact, a vertex for the Point-to-MultiPoint network does not appear in the graph of the link-state database.



                                                  **FROM**
                +---+      +---+
                |RT3|      |RT4|              |RT3|RT4|RT5|RT6|
                +---+      +---+        *  --------------------
                I3|    N2    |I4        *  RT3|   | X | X | X |
            +----------------------+    T  RT4| X |   |   | X |
                I5|          |I6        O  RT5| X |   |   | X |
                +---+      +---+        *  RT6| X | X | X |   |
                |RT5|      |RT6|        *   I3| X |   |   |   |
                +---+      +---+            I4|   | X |   |   |
                                            I5|   |   | X |   |
                                            I6|   |   |   | X |



                    Figure 1b: Network map components
                       Point-to-MultiPoint networks


