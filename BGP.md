BGP is an exterior gateway protocol (EGP) that is used to exchange routing information among routers in different autonomous systems (ASs). 

BGP uses network reachability information to construct a graph of AS connectivity, which enables BGP to remove routing loops and enforce policy decisions at the AS level.

Multiprotocol BGP (MBGP) extensions enable BGP to support IP version 6 (IPv6). MBGP defines the attributes MP_REACH_NLRI and MP_UNREACH_NLRI, which are used to carry IPv6 reachability information. Network layer reachability information (NLRI) update messages carry IPv6 address prefixes of feasible routes.

BGP allows for policy-based routing.You can use routing policies to choose among multiple paths to a destination and to control the redistribution of routing information.

BGP uses TCP as its transport protocol, using port 179 for establishing connections.

Running over a reliable transport protocol eliminates the need for BGP to implement update fragmentation, retransmission, acknowledgment, and sequencing.

Autonomous Systems
An autonomous system (AS) is a set of routers that are under a single technical administration and normally use a single interior gateway protocol and a common set of metrics to propagate routing information within the set of routers. To other ASs, an AS appears to have a single, coherent interior routing plan and presents a consistent picture of what destinations are reachable through it.

The routing information that BGP systems exchange includes the complete route to each destination, as well as additional information about the route. 

AS Path: Route to each destination(contains the path in terms of AS numbers)
Attributes: Also called Path attributes, specify the attributes that provide additional route information.

BGP supports two types of exchanges of routing information

IBGP: Within an AS

EBGP: Between AS's

![g017005](https://user-images.githubusercontent.com/9028357/153530589-b2288f56-c5cb-45b2-ab26-b0d116210050.gif)

A BGP system shares network reachability information with adjacent BGP systems, which are referred to as neighbors or peers.

BGP systems are arranged into groups.

IBGP: All peers in a group are called *internal peers* and are in the same AS. 



## BGP Peering:

- BGP does not use broadcast or multicast to “discover” other BGP neighbors.
- Neighbors have to be configured manually and BGP uses TCP port 179 for the connection.
- BGP supports only the destination-based forwarding paradigm
- 