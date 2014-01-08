EnvR is the first node on a tree determining the lighting situation of a worldspace. These settings are global, which means that they apply to all the rooms within a worldspace. One entry accounts for two such situations. It seems to go like this:

0x00 int8 firstClearColoIndex; //Index of the Colo entry to use for clear weather<br>
0x01 int8 firstRainingColoIndex; //Index of the Colo entry to use for rainy weather<br>
0x02 int8 firstSnowingColoIndex; //Index of the Colo entry to use for snowy weather (This is just a               guess)<br>
0x03 int8 firstUnknown2ColoIndex; //Index of the Colo entry to use for an unknown condition<br>

0x04 int8 secondClearColoIndex;<br>
0x05 int8 secondRainingColoIndex;<br>
0x06 int8 secondSnowingColoIndex;<br>
0x07 int8 secondUnknown2ColoIndex;<br>


Colo. This branches lighting based on the time of day. Each entry is made up of these fields:

0x00 int8 dawnPaleIndex; //Index of Pale entry to use for dawn<br>
0x01 int8 morningPaleIndex; //Index of Pale entry to use for morning<br>
0x02 int8 noonPaleIndex; //Index of Pale entry to use for noon<br>
0x03 int8 afternoonPaleIndex; //Index of Pale entry to use for the evening<br>
0x04 int8 duskPaleIndex; //Index of Pale entry to use for dusk<br>
0x05 int8 nightPaleIndex; //Index of Pale entry to use for night<br>


Pale contains misc. RGB data for worldspaces. The fields for one entry are defined as follows:

0x00 int8 actAmbientRValue;<br>
0x01 int8 actAmbientGValue;<br>
0x02 int8 actAmbientBValue;<br>

0x03 int8 shadowRValue;<br>
0x04 int8 shadowGValue;<br>
0x05 int8 shadowBValue;<br>

0x09 int8 roomAmbientRValue;<br>
0x0A int8 roomAmbientGValue;<br>
0x0B int8 roomAmbientBValue;<br>

0x0C int8 waveRValue;<br>
0x0D int8 waveGValue;<br>
0x0E int8 waveBValue;<br>

0x0F int8 oceanRValue;<br>
0x10 int8 oceanGValue;<br>
0x11 int8 oceanBvalue;<br>

0x18 int8 doorwayColorRValue;<br>
0x19 int8 doorwayColorGValue;<br>
0x1A int8 doorwayColorBValue;<br>

0x21 int8 virtIndex; //Index of Virt entry to use for skybox colors<br>

0x24 int8 oceanFadeIntoRValue;<br>
0x25 int8 oceanFadeIntoGValue;<br>
0x26 int8 oceanFadeIntoBValue;<br>


Virt contains color data for the skybox. One entry consists of:

0x10 int8 horizonCloudRValue;<br>
0x11 int8 horizonCloudGValue;<br>
0x12 int8 horizonCloudBValue;<br>
0x13 int8 unknown1;<br>

0x14 int8 centerCloudRValue;<br>
0x15 int8 centerCloudGValue;<br>
0x16 int8 centerCloudBValue;<br>
0x17 int8 unknown2;<br>

0x18 int8 centerSkyRValue;<br>
0x19 int8 centerSkyGValue;<br>
0x1A int8 centerSkyBValue;<br>

0x1B int8 horizonRValue;<br>
0x1C int8 horizonGValue;<br>
0x1D int8 horizonBValue;<br>

0x1E int8 skyFadeToRValue;<br>
0x1F int8 skyFadeToGValue; //Color to fade to from centerSky<br>
0x20 int8 skyFadeToBValue;<br>

Theorized Editor Mockup:
![Yay](http://i.imgur.com/Yf1o55N.png)