# Header Format
The stage.dzs file format is composed of a header and then multiple chunks with differing data. The file header is only 4 bytes long and identifies how many chunks there are. The next section of the file is the chunk headers which have the format as follows: 

FileHeader - (0x4/4 Bytes in Length)
* 0x0: NumChunks (UInt32)

ChunkHeader - (0xC/12 Bytes in Length)
* 0x0: Tag - ASCII (4 bytes)
* 0x4: ElementCount (UInt32)
* 0x8: Offset (From start of File) (UInt32)

Known List of Formats:
* 2DMA - Onscreen Mini-Map?
* ACTR - Actor Info (pos/rot/etc.)
* AROB - Unknown. Identical in layout to RARO
* CAMR - ? Camera related info
* Colo - Part of Environment Lighting
* DMAP - ???
* EnvR - Part of Environment Lighting
* Evnt - Room Events
* FILI - ???
* FLOR - Related to Multi-Floor dungeons
* LGHT - Interior Lightsource
* LBNK - Padding?
* MECO - ???
* MEMA - ???
* MULT - Room model X/Z translation
* PATH - ???
* PLYR - Player Spawn Points
* Pale - Part of Environment Lighting
* PPNT - ???
* RARO - ??? - Identical in structure to AROB
* RCAM - Sets camera behavior
* RPAT - ???
* RPPN - Path waypoints
* RTBL - Room Table? Matches up with rooms, unknown.
* SCLS - Exit List 
* SCOB - Environmental Actors (ie: Light)
* SHIP - King of Red Lions spawn points.
* SOND - ??? (Presumed ambient sound info?)
* STAG - Room Properties
* TGDR - Doors
* TRES - Treasure Chests
* Virt - Part of Environment Lighting

# Chunk Formats
###STAG
Room Properties
Stage Format - (0x14/20 Bytes in Length)
* 0x0: Unknown (0x9/9 Bytes in Length) - Always "3F 80 00 00 48 1C 40 00 00"
* 0x9: Key Counter Display (Short)
* 0xB: Unknown (Short)
* 0xD: Weapon Usage (Short)
* 0xF: Unknown (0x5/5 Bytes in Length)

###RTBL
Unfinished. See [the RTBL Wiki Entry for the most up to date information.](https://github.com/pho/WindViewer/wiki/RTBL)

###SCLS
Exit List - (0xC/12 Bytes in Length)
* 0x0: Folder of Destination Map in ASCII (0x8/8 bytes) (ie: "kaze")
* 0x8: Spawn Point # (byte)
* 0x9: Room Number (in hex?) (byte)
* 0xA: Exit Type (door, upwards teleport, etc.)
* 0xB: Padding? 0xFF


###ACTR
Actor Format - (0x20/32 Bytes in Length)
* 0x0: Tag - ASCII (0x8/8 bytes) 
* 0x8: Parameters (UInt32)
* 0xC: X Pos (Float)
* 0x10: Y Pos (Float)
* 0x14: Z Pos (Float)
* 0x18: X Rot (Short)
* 0x1A: Y Rot (Short)
* 0x1C: Z Rot (Short)
* 0x1E: Unknown (Short) - Seems to be Padding, 0xFFFF

PLYR Chunks and TRES (Treasure) Chunks appear to be similar. 

###EVNT
Event Format - (0x18/24 Bytes in Length)
* 0x0: Unknown (byte) - Mostly 0xFF
* 0x1: Event Name (see /stage/dat/event_list.dat) (0xF/15 Bytes long)
* 0x10: Unknown (byte)
* 0x11: Unknown (byte)
* 0x12: Unknown (byte)
* 0x13: Unknown (byte)
* 0x14: Room Number (byte) - Matches in file names, (ie: Room44.arc) - not always set
* 0x15: Unknown (3 bytes) - Padding? Often 0xFFFFFF

