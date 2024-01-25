# RenderWare Binary Stream - EA Custom Sections

The general structure of .rws and .dff files is the normal Renderware Binary Stream format, described in many places online.

EA Redwood Shores created their own set of custom sections for this format. The Vendor ID is set as `0x0000EA`.

Below is a list of all known sections that use the EA Vendor ID. Some of these do not appear in The Simpsons Game, and others appear in earlier EARS games with slight changes.

## EARS_MaterialData - 0x0000EA13
Unknown. Appears alongside Material Effects PLG.

## 0x0000EA15
Unknown. Appears alongside EARS_Mesh.

## EARS_MeshPlugin - 0x0000EA16
Unknown. Appears alongside EARS_Mesh, and also as a child of an extension of the Clump.

## EARS_LtMap2 - 0x0000EA2D
Unknown.

## EARS_RpPartialInstance - 0x0000EA2E
Unknown.

## EARS_TexturePlugin - 0x0000EA2F
Unknown.

## EARS_Mesh - 0x0000EA33

This custom section stores all the mesh data needed to display an object. A RWS file can contain multiple EARS_MESHes. Each EARS_MESH can have multiple sub-meshes. Normals, triangle strip data, UVs, vertex colors, and possibly more are stored in this section.

This section is always the child of a Extension section, which is the child of a Geometry section.

```
(Little Endian Header)
4 bytes - Unknown.
int - Data Block offset. Relative offset from the end of the LE Header.
int - Data Block size.

(Rest of the file is in Big Endian)

Constant - 0xBFBFBFBF
4 bytes - Unknown.
int - Data Block offset. Relative offset from the end of the LE Header.
int - Data Block size.
4 bytes - Unknown.

int - Amount of entries in the table.
int - Amount of sub-meshes.

For each entry in table:
   8 bytes - Unknown.

(Submesh Headers)
For each submesh:
   Constant - 0xEA4D63EC
   int - Size of Submesh Info Block.
   int - Offset to Submesh Info Block from end of the LE Header.

(Submesh Info Blocks)
For each submesh:
   Constant - 0x00030002
   4 bytes - Unknown. One of { FB37683B, 0628A186, 72127102, B5F1839E, B5F8FBF2, 24D26B66, 98FB7BC2, CB2E2E91, 8BD0DD9C, FA9AD6B7, 7A274CDC, E73DD999 } Reappears in the Mystery Block.
   4 bytes - Unknown.
   int - Offset to Mesh Data Description Block
   4 bytes - Unknown. Possibly the number of material splits.
   4 bytes - Unknown.
   4 bytes - Unknown. Possibly the number of material splits.
   20 bytes - Unknown. Most likely always zeros.
   int - Size of Mystery Block.
   int - Offset to Mystery Block from end of the LE header.

   (Mesh Data Description Block)
   int - Size of the Vertex Data Block.
   int - Size of each entry in the Vertex Data Block
   8 bytes - Unknown.
   int - Offset to the Vertex Data Block from the start of the Data Block.
   20 bytes - Unknown.
   int - Size of the Strip Block.
   4 bytes - Unknown.
   int - Offset to the Strip Block from start of the Data Block.
   float32 - Bounding Sphere X.
   float32 - Bounding Sphere Y.
   float32 - Bounding Sphere Z.
   float32 - Bounding Sphere Radius.

   (A whole bunch of unknown bytes, that changes amount per-file)

   (Mystery Block, most likely holds material splits?)
   4 bytes - Number of inner blocks.
   4 bytes - Unknown.
   Constant - 0xDEADBEEF
   For each inner block:
      int - Offset to inner block from end of the LE header.

   (Inner Block is 216 bytes long)
   16 bytes - Unknown. Always 0xB5F1839E-00000010-00000074-80002060?
   4 bytes - Unknown. Offset? (A)
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x52531102-8A5F5207?
   4 bytes - Unknown. Offset? (Same as A?)
   8 bytes - Unknown. Always 0x52541105-5C56193F?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x52561102-DB786CB9?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x52579101-DF4736E3?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x52580101-05A01302?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x525A1102-FB6EEC34?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x525B1102-41F5A2B1?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x52480102-C2A64F8C?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-1411C4EB?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-FA7ABA8A?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-54787C22?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-3B01A82E?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-F7EB37A0?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-FE45521E?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-368DA23D?
   4 bytes - Unknown. Offset?
   8 bytes - Unknown. Always 0x5300130E-B4DDB76D?
   4 bytes - Unknown. Offset?

   (Rest of the Mystery Block is unknown. Mix of 0xEDEDEDED, 1.0 and 0.75, and hashes?)

(Data Block)
For each submesh:
   (Strip Block)
   List of 2 byte indices. Each strip is terminated with 0xFFFF.
   
   (Vertex Data Block)
   float32 - Z position.
   float32 - Y position.
   float32 - X position.
   (If normals present)
      10 bits - Two's Complement Z Normal. (1 bit for sign, 9 bits for value. If sign is 1, result is value - 512)
      11 bits - Two's Complement Y Normal. (1 bit for sign, 10 bits for value. If sign is 1, result is value - 1024)
      11 bits - Two's Complement X Normal. (1 bit for sign, 10 bits for value. If sign is 1, result is value - 1024)
   (If vertex colors present)
      4 bytes - RGBA.
   (Rest of Vertex Data Block contains the UVs and alpha values, but these have not been nailed down fully yet.)
```