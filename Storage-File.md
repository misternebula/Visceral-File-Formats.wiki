# .str Storage File

All values in Big Endian unless stated.

```
4 bytes - Magic (53 54 6F 63) "SToc"
int - Version. 7 in TSG.
byte - Section count.
byte - Platform ID (6 for TSG PS3)
2 bytes - Padding
int - Pointer to stream file. Only populated when loaded into memory, 0x00000000 otherwise.
int - Pointer to section array. Most likely always points to immediately after the pointer (0x00000014).

For each section:
   int - MemPolicy ID
   int - Compressor ID
   int - Data size. How many bytes the section actually takes up in the file. Cannot be higher than Read Size.
   int - Alloc size. Unknown. Seems to always be the same as Read Size.
   int - Read size. How many bytes the section is allocated in the file. Seems to be multiple of 4096.
   int - Read offset.

(Padding to 0x800 alignment)

For each section, repeating until the section is full:
   2 bytes - Compression state. 10FB for refpack compression, 1607 for no compression, 2207 for data blob loading(?).
   2 bytes - Padding.
   int (Little endian) - Size of file, including Header Size int.
   4 bytes - Unknown. Always FFFF0218?
   int - Header size. Does not include itself.

   (If header size is greater than 0)
      int - Filename string length
      byte[] - Filename string
      16 bytes - GUID
      int - Resource type string length
      byte[] - Resource type string
      int - Filepath string length
      byte[] - Filepath string
      12 bytes - Unknown
      int - Size of file data.
      Unknown bytes until end of header. Padding?

   byte[] - File data.
```