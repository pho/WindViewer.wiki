SOND serves as a source for ambient noises not found in the current location's music.

    0x00 string "sndpath";
    0x08 vector3 sourceCoords;
    0x14 int8 unknown1; //typically 00, but one example had 08
    0x15 int8 padding;
    0x16 int8 unknown2; //typically FF, but Outset's entries have the room number, 0x2C, here
    0x17 int8 soundID;
    0x18 int8 soundRadius;
    0x19 int8 padding;
    0x1A int8 padding;
    0x1B int8 padding;