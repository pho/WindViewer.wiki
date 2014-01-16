_Note: I couldn't get the code button to work correctly so I had to do "order list," but that's okay because it doesn't copy the numbers specifying what line of code you're on._

##Yaz0

**Yaz0 is a hybrid of RLE compression. (ShizZie says: "This is somewhat misleading. Run length encoding is only compression on a character-to-character basis, i.e. aaabbbbcccccc encodes to a2b3c5. Yaz0 compresses string-to-string, so it's more like LZMA."**

You can see if you're dealing with the following compression if the first 
4 bytes of the 16 byte long header contains Y a z 0. The second 4 bytes are in big-endian(uint32) and tells you how large the decompressed datais as well has give you a frame of reference on the size of your buffer. The following 8 bytes are always zero. 

"First you read a "code" byte that tells you for the next 8 "read operations" what you have to do. Each bit of the "code" byte represents one "read operation" (from left to right, that is, 0x80 first, 0x01 last). If the bit is 1, copy one byte from the input buffer to the output buffer. Easy. If the bit is 0, things are a little bit more complicated, RLE compressed data is ahead. You have to read the next two bytes to decide how long your run is and what you should write to your output buffer.

15      8      7      0

a	b	 	 

The upper nibble of the first byte (a) contains the information you need to determine how many bytes you're going to write to your output buffer for this "read operation". if a == 0, then you have to read a third byte from your input buffer, and add 0x12 to it. Otherwise, you simply add 2 to a. This is the number of bytes to write ("count") in this "read operation". byte2 and the lower nibble of byte1 (b) tell you from where to copy data to your output buffer: you move (dist = (b < <8) - byte2 + 1) bytes back in your outputBuffer and copy "count" bytes from thereto the end of the buffer. Note that count could be greater than dist which means that the copy source and copy destination might overlap." ~said it better than I could've.

###Decompression code

_//src points to the yaz0 source data (to the "real" source data, not at the header!) 
//dst points to a buffer uncompressedSize bytes large (you get uncompressedSize from 
//the second 4 bytes in the Yaz0 header). _
 
1. void decode(u8* src, u8* dst, int uncompressedSize) 
2. { 
3. int srcPlace = 0, dstPlace = 0; //current read/write positions 
4. u32 validBitCount = 0; //number of valid bits left in "code" byte 
5. u8 currCodeByte; 
6.     while(dstPlace < uncompressedSize) 
7.     { 
8.         //read new "code" byte if the current one is used up 
9.         if(validBitCount == 0) 
10.         { 
11.             currCodeByte = src[srcPlace]; 
12.             ++srcPlace; 
13.             validBitCount = 8; 
14.         } 
15.         if((currCodeByte & 0x80) != 0) 
16.         { 
17.             //straight copy 
18.             dst[dstPlace] = src[srcPlace]; 
19.             dstPlace++; 
20.             srcPlace++; 
21.         } 
22.         else 
23.         { 
24.             //RLE part 
25.             u8 byte1 = src[srcPlace]; 
26.             u8 byte2 = src[srcPlace + 1]; 
27.             srcPlace += 2; 
28.             u32 dist = ((byte1 & 0xF) < < 8) - byte2; 
29.             u32 copySource = dstPlace - (dist + 1); 
30.             u32 numBytes = byte1 > > 4; 
31.             if(numBytes == 0) 
32.             { 
33.                 numBytes = src[srcPlace] + 0x12; 
34.                 srcPlace++; 
35.             } 
36.             else 
37.                 numBytes += 2; 
38.             //copy run 
39.             for(int i = 0; i < numBytes; ++i) 
40.             { 
41.                 dst[dstPlace] = dst[copySource]; 
42.                 copySource++; 
43.                 dstPlace++; 
44.             } 
45.         } 
46.         //use next bit from "code" byte 
47.         currCodeByte < <= 1; 
48.         validBitCount-=1;  
49.     } 
50. }

##Yay0

**This format is used to store the fonts in the BIOS/IPL. It is compressed similar to the the Zelda 64 'Yaz0' compression.**

0x000 ;Yay0
0x0004 ;size of decoded data in bytes
0x0008 ;offset to link table
0x000c ;offset to non-linked chunks and count modifiers table
0x0010 ;packed data (32 bit words) with 0 being a linked chunk and 1 being non linked chunk

###Decompression code

1. void Decode(void *s, void *d) 
2. { 
3. u32 i, j, k; 
4. u32 p, q; 
5. u32 cnt; 
6.     i = r21 = *(u32 *)(s + 4); // size of decoded data 
7.     j = r29 = *(u32 *)(s + 8); // link table 
8.     k = r23 = *(u32 *)(s + 12); // byte chunks and count modifiers 
9.     q = r31 = 0; // current offset in dest buffer 
10.     cnt = r28 = 0; // mask bit counter 
11.     p = r24 = 16; // current offset in mask table 
12.     do 
13.     { 
14.         // if all bits are done, get next mask 
15.         if(cnt == 0) 
16.         { 
17.             // read word from mask data block 
18.             r22 = *(u32 *)(s + p); 
19.             p += 4; 
20.             cnt = 32; // bit counter 
21.         } 
22.         // if next bit is set, chunk is non-linked 
23.         if(r22 & 0x80000000) 
24.         { 
25.             // get next byte 
26.             *(u8 *)(d + q) = *(u8 *)(s + k); 
27.             k++; q++; 
28.         } 
29.         // do copy, otherwise 
30.         else 
31.         { 
32.             // read 16-bit from link table 
33.             r26 = *(u16 *)(s + j); 
34.             j += 2; 
35.             // 'offset' 
36.             r25 = q - (r26 & 0xfff); 
37.             // 'count' 
38.             r30 = r26 > > 12; 
39.             if(r30 == 0) 
40.             { 
41.                 // get 'count' modifier 
42.                 r5 = *(u8 *)(s + k); 
43.                 k++; 
44.                 r30 = r5 + 18; 
45.             } 
46.             else r30 += 2; 
47.             // do block copy 
48.             r5 = d + r25; 
49.             for(i=0; i<r30; i++) 
50.             { 
51.                 *(u8 *)(d + q) = *(u8 *)(r5 - 1); 
52.                 q++; r5++; 
53.             } 
54.         } 
55.         // next bit in mask 
56.         r22 < <= 1; 
57.         cnt--; 
58.     } while(q < i); 
59. }