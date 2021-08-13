## RIP VS OSPF

| Attribute       | RIP                                         | OSP                                     |
|-----------------|---------------------------------------------|-----------------------------------------|
| type            | distance vector                             | link state                              |
| hops            | 15 max                                      | unlimited                               |
| Route sharing   | broadcasts to all routers                   | Uses IP multicast to adjacent routers.  |
| Route updates   | Periodically full routing table is sent     | LSU is sent on when there is a change   |
| Convergence     | Slow, as changes are sent only periodically | Fast as changes are sent immediately    |
| Network type    | Flat, no concept of areas                   | Supports, areas                         |
| External routes | Yes, but adds to Routing table              | Yes, stores separately                  |

- Routers connected by point-to-point networks, Point-to-MultiPoint networks, and virtual links always become adjacent. 
- On broadcast and NBMA networks, all routers become adjacent to both the Designated Router and the Backup Designated
  Router.

  An adjacency should be established with a bidirectional neighbor
        when at least one of the following conditions holds:

        o   The underlying network type is point-to-point

        o   The underlying network type is Point-to-MultiPoint

        o   The underlying network type is virtual link

        o   The router itself is the Designated Router

        o   The router itself is the Backup Designated Router

        o   The neighboring router is the Designated Router

        o   The neighboring router is the Backup Designated Router


            +---+                                         +---+
            |RT1|                                         |RT2|
            +---+                                         +---+

            Down                                          Down
                            Hello(DR=0,seen=0)
                       ------------------------------>
                         Hello (DR=RT2,seen=RT1,...)      Init
                       <------------------------------
            ExStart        D-D (Seq=x,I,M,Master)
                       ------------------------------>
                           D-D (Seq=y,I,M,Master)         ExStart
                       <------------------------------
            Exchange       D-D (Seq=y,M,Slave)
                       ------------------------------>
                           D-D (Seq=y+1,M,Master)         Exchange
                       <------------------------------
                           D-D (Seq=y+1,M,Slave)
                       ------------------------------>
                                     ...
                                     ...
                                     ...
                           D-D (Seq=y+n, Master)
                       <------------------------------
                           D-D (Seq=y+n, Slave)
             Loading   ------------------------------>
                                 LS Request                Full
                       ------------------------------>
                                 LS Update
                       <------------------------------
                                 LS Request
                       ------------------------------>
                                 LS Update
                       <------------------------------
             Full


                        LS Type   Description
                        ___________________________________
                        1         Router-LSAs
                        2         Network-LSAs
                        3         Summary-LSAs (IP network)
                        4         Summary-LSAs (ASBR)
                        5         AS-external-LSAs


## Routing Table

- There is a single routing table in each router.
- Several routing table entries may match the destination address. In this case, the "best match" is the routing table entry that
  provides the most specific (longest) match.
- 