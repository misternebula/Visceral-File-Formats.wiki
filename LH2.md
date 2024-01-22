# LH2

This file holds translation data.

Columns hold each language and the translation key.
Rows hold an individual string to be translated.

## File Format

```
Constant 4 Bytes - 32 48 43 4C ("2HCL")
uint32 - Total size of the file in bytes.

Unknown 8 bytes.

uint32 - Number of rows in the translation table.
uint32 - Number of columns in the translation table.

(Only populated when file is loaded into RAM)
uint32 - Pointer to Hashed string ID list.
uint32 - Pointer to table lists.

For each row:
  uint32 - Hash of entry key.

Unknown 8 bytes.
 
For each column: 
  For each row:
    uint32 - Offset to corresponding string data. Offset from start of the file (0x00).

For each column: 
  For each row:
    String - String data. Terminated with a null (0x00).
```


