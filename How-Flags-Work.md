| Bit   | Flag Type        | Description              |
|-------|------------------|--------------------------|
| 7-5   | Broadcast/Group/NAK    | 100 = Broadcast Message <br><br> 000 = Direct Message <br> 001 = ACK of Direct Message <br> 000 = NAK of Direct Message <br><br> 110 = Group Broadcast Message <br> 010 = Group Cleanup Direct Message <br> 011 = ACK of Group Cleanup Direct Message <br> 111 = NAK of Group Cleanup Direct Message |
| 4     | Extended Message | 0 = Standard message <br> 1 = Extended Message |
| 3-2   | Hops left        | 00 = 0 hops left <br> 01 = 1 hops left <br> 10 = 2 hops left <br> 11 = 3 hops left |              
| 2-1   | Max Hops         | 00 = No hops <br> 01 = 1 hops <br> 10 = 2 hops <br> 11 = 3 hops |