EnvR is the first node on a tree determining the lighting situation of a worldspace. One entry seems to account for two such situations - perhaps day and night. It seems to go like this:

0x00 int8 firstClearColoIndex;
0x01 int8 firstRainingColoIndex;
0x02 int8 firstSnowingColoIndex;
0x03 int8 firstUnknown2ColoIndex;

0x04 int8 secondOrEventClearColoIndex;
0x05 int8 secondOrEventRainingColoIndex;
0x06 int8 secondOrEventSnowingColoIndex;
0x07 int8 secondOrEventUnknown2ColoIndex;


Colo. This branches lighting based on the time of day.

0x00 int8 dawnPaleIndex;
0x01 int8 morningPaleIndex;
0x02 int8 noonPaleIndex
0x03 int8 afternoonPaleIndex;
0x04 int8 duskPaleIndex;
0x05 int8 nightPaleIndex;


Pale contains misc. RGB data for worldspaces. The fields are defined as follows:

0x00 int8 actAmbientRValue;
0x01 int8 actAmbientGValue;
0x02 int8 actAmbientBValue;

0x03 int8 shadowRValue;
0x04 int8 shadowGValue;
0x05 int8 shadowBValue;

0x09 int8 roomAmbientRValue;
0x0A int8 roomAmbientGValue;
0x0B int8 roomAmbientBValue;

0x0C int8 waveRValue;
0x0D int8 waveGValue;
0x0E int8 waveBValue;

0x0F int8 oceanRValue;
0x10 int8 oceanGValue;
0x11 int8 oceanBvalue;

0x18 int8 doorwayColorRValue;
0x19 int8 doorwayColorGValue;
0x1A int8 doorwayColorBValue;

0x21 int8 virtIndex; //Index of Virt entry to use for skybox colors

0x24 int8 oceanFadeIntoRValue;
0x25 int8 oceanFadeIntoGValue;
0x26 int8 oceanFadeIntoBValue;


Virt contains color data for the skybox.

0x10 int8 horizonCloudRValue;
0x11 int8 horizonCloudGValue;
0x12 int8 horizonCloudBValue;
0x13 int8 unknown1;

0x14 int8 centerCloudRValue;
0x15 int8 centerCloudGValue;
0x16 int8 centerCloudBValue;
0x17 int8 unknown2;

0x18 int8 centerSkyRValue;
0x19 int8 centerSkyGValue;
0x1A int8 centerSkyBValue;

0x1B int8 horizonRValue;
0x1C int8 horizonGValue;
0x1D int8 horizonBValue;

0x1E int8 skyFadeToRValue;
0x1F int8 skyFadeToGValue; //Color to fade to from centerSky
0x20 int8 skyFadeToBValue;

