LGHT is a pretty simple chunk. A Vector3 which determines the lights position, followed by what is some form of uniform scale, most likely an Intensity radius. Followed by FF FF FF 00 and then a bunch of FF's.

Example LGHT Chunk:

`3F A6 72 54 44 CE A7 17 C4 19 4C F5 //Position`

 `3F 80 00 00 3F 80 00 00 3F 80 00 00 //Scale (Intensity)`

 `FF FF FF 00 FF FF FF FF FF FF FF FF  //Unknown`

 `FF FF FF FF FF FF FF FF`