| Byte | Value       | Description                    |
|------|------------ |--------------------------------|
| 0    | 0x02        | Start of PLM Packet            |
| 1    | 0x62        | Message Type (Standard Message)|
| 2    | TO Address  | First Hex in Device ID         |  
| 3    | TO Address  | Second Hex in Device ID        |  
| 4    | TO Address  | Third Hex in Device ID         |  
| 5    | Flags       | Message Flags                  |
| 6    | Command 1   | Command to execute             |
| 7    | Command 2   | Command modifier Flags         |

### Example (Turn on 3A.F6.30)
|0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 |
|------|------|------|------|------|------|------|------|
| 0x02 | 0x62 | 0x3A | 0F6  | 0x30 | 0x0F | 0x11 | 0xFF |
