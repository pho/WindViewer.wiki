LGHT is a pretty simple chunk. A Vector3 which determines the lights position, followed by what is some form of uniform scale, most likely an Intensity radius. This is followed by an RGB(A?) color value, one byte each. The final 00 (A?) might actually just be padding and it might be filled with extra FF's for padding since LGHT comes at the end of the file.

Example LGHT Chunk:

`3F A6 72 54 44 CE A7 17 C4 19 4C F5 //Position`

 `3F 80 00 00 3F 80 00 00 3F 80 00 00 //Scale (Intensity)`

 `FF FF FF 00 FF FF FF FF FF FF FF FF  //R, G, B, 00, Rest unknown.`

 `FF FF FF FF FF FF FF FF`