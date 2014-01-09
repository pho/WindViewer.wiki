The PLYR chunk and its entries define spawn points where Link enters maps. It is laid out like this:

0x08 int8 evntIndex; //Specifies an event from the DZS file to play upon spawning. FF means no event<br>
0x09 int8 unknown1; //Padding?<br>
0x0A int8 spawnType; //How Link enters the room<br>
0x0B int8 roomNum; //room number of the room the spawn is in<br>
0x0C int spawnXCoord;<br>
0x10 int spawnYCoord;<br>
0x14 int spawnZCoord;<br>
0x18 int16 xRotation;<br>
0x1A int16 yRotation;<br>
0x1C int16 zRotation;<br>