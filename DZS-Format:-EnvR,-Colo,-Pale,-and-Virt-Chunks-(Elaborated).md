EnvR is the first node on a tree determining the lighting situation of a worldspace. These settings are global, which means that they apply to all the rooms within a worldspace. One entry accounts for two such situations. It seems to go like this:

    0x00 int8 firstClearColoIndex; //Index of the Colo entry to use for clear weather
    0x01 int8 firstRainingColoIndex; //Index of the Colo entry to use for rainy weather
    0x02 int8 firstSnowingColoIndex; //Index of the Colo entry to use for snowy weather (This is just a guess)
    0x03 int8 firstUnknown2ColoIndex; //Index of the Colo entry to use for an unknown condition

    0x04 int8 secondClearColoIndex;
    0x05 int8 secondRainingColoIndex;
    0x06 int8 secondSnowingColoIndex;
    0x07 int8 secondUnknown2ColoIndex;


Colo. This branches lighting based on the time of day. Each entry is made up of these fields:

    0x00 int8 dawnPaleIndex; //Index of Pale entry to use for dawn
    0x01 int8 morningPaleIndex; //Index of Pale entry to use for morning
    0x02 int8 noonPaleIndex; //Index of Pale entry to use for noon
    0x03 int8 afternoonPaleIndex; //Index of Pale entry to use for the evening
    0x04 int8 duskPaleIndex; //Index of Pale entry to use for dusk
    0x05 int8 nightPaleIndex; //Index of Pale entry to use for night


Pale, with a length of 0x2C, contains misc. RGB data for worldspaces. The fields for one entry are defined as follows:

    0x00 int8 actAmbientRValue;
    0x01 int8 actAmbientGValue;
    0x02 int8 actAmbientBValue;

    0x03 int8 shadowRValue;
    0x04 int8 shadowGValue;
    0x05 int8 shadowBValue;

    0x06 int8 fillLightRValue;
    0x07 int8 fillLightGValue;
    0x08 int8 fillLightBValue;

    0x09 int8 roomAmbientRValue;
    0x0A int8 roomAmbientGValue;
    0x0B int8 roomAmbientBValue;

    0x0C int8 waveRValue;
    0x0D int8 waveGValue;
    0x0E int8 waveBValue;

    0x0F int8 oceanRValue;
    0x10 int8 oceanGValue;
    0x11 int8 oceanBvalue;

    0x12 int8 unknownWhite1RValue;
    0x13 int8 unknownWhite1GValue; //Typically this is pure white or just off of it
    0x14 int8 unknownWhite1BValue;

    0x15 int8 unknownWhite2RValue;
    0x16 int8 unknownWhite2GValue; //Ditto here
    0x17 int8 unknownWhite2BValue;

    0x18 int8 doorwayColorRValue;
    0x19 int8 doorwayColorGValue;
    0x1A int8 doorwayColorBValue;

    0x1E int8 fogRValue;
    0x1F int8 fogGValue;
    0x20 int8 fogBValue;

    0x21 int8 virtIndex; //Index of Virt entry to use for skybox colors

    0x22 int8 padding;
    0x23 int8 padding;

    0x24 int8 oceanFadeIntoRValue;
    0x25 int8 oceanFadeIntoGValue;
    0x26 int8 oceanFadeIntoBValue;
    0x27 int8 oceanFadeIntoUnknown; //Alpha?

    0x28 int8 shoreFadeIntoRValue;
    0x29 int8 shoreFadeIntoGValue;
    0x2A int8 shoreFadeIntoBValue;
    0x2B int8 shoreFadeIntoUnknown; //Alpha?

Virt contains color data for the skybox. One entry consists of:

    0x10 int8 horizonCloudRValue;
    0x11 int8 horizonCloudGValue;
    0x12 int8 horizonCloudBValue;
    0x13 int8 horizonCloudUnknown; //Alpha?

    0x14 int8 centerCloudRValue;
    0x15 int8 centerCloudGValue;
    0x16 int8 centerCloudBValue;
    0x17 int8 centerCloudUnknown; //Alpha?

    0x18 int8 centerSkyRValue;
    0x19 int8 centerSkyGValue;
    0x1A int8 centerSkyBValue;

    0x1B int8 horizonRValue;
    0x1C int8 horizonGValue;
    0x1D int8 horizonBValue;

    0x1E int8 skyFadeToRValue;
    0x1F int8 skyFadeToGValue; //Color to fade to from centerSky
    0x20 int8 skyFadeToBValue;

    0x21 int8 padding;
    0x22 int8 padding; //Entries would be 0x21 bytes long without these. Ick.
    0x23 int8 padding;

Theorized Editor Mockup:

![Yay](http://i.imgur.com/Yf1o55N.png)