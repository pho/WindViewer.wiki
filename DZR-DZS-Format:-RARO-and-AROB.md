RARO and AROB are two chunk names for the same function. They are points to which the camera goes to when RCAM or CAMR so needs.

    0x0 vector3 pointCoords;
    0xC xyzRotation; //each is a short. Apparently you divide the short by 182.04444444444444 to get the actual value but I dunno how it works
    0x12 int16 padding;