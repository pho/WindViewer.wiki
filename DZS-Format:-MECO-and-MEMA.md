MECO and MEMA deal with how the engine allocates data. Note that this doc needs further investigation. The info here should be relatively viable, though.

MECO's length is dependent on how many rooms there are in the worldspace, as it seems to give each room a memory pool to fill. This two-byte structure is repeated however many times is needed:

    0x00 int8 roomNum;
    0x01 int8 memaIndex;

A MEMA entry appears to give the engine a memory size to allocate for a room with that entry's index. One entry is just four bytes long:

    0x00 int32 memSize;