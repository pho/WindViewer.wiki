The PLYR chunk and its entries define spawn points where Link enters maps. It is laid out like this:

0x08 int8 evntIndex; //Specifies an event from the DZS file to play upon spawning. FF means no event
0x09 int8 unknown1; //Padding?
0x0A int8 spawnType; //How Link enters the room
0x0B int8 roomNum; //room number of the room the spawn is in
0x0C int spawnXCoord;
0x10 int spawnYCoord;
0x14 int spawnZCoord;
0x18 int16 xRotation;
0x1A int16 yRotation;
0x1C int16 zRotation;