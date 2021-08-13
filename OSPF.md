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

