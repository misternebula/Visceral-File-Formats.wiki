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
   4 bytes - Hash of the shader used. (See below.)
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

   48(?) bytes - Unknown.

   For each material split:
      int - Number of indices (including 0xFFFF restarts)
      28 bytes - Unknown.
      4 bytes - Offset from start of strip block? (Different on last split?)

   52(?) bytes - Unknown.

   (Mystery Block, most likely holds shader arguments?)
   4 bytes - Number of inner blocks.
   4 bytes - Unknown.
   Constant - 0xDEADBEEF
   For each inner block:
      int - Offset to inner block from end of the LE header.

   (Inner Block)
   4 bytes - Shader hash.
   12 bytes - Unknown. Same in both blocks.
   4 bytes - Unknown. Offset?
   4 bytes - Unknown. Offset?

   The rest of the inner block then consists of 8 byte blocks, followed by a 4 byte offset. What determines the count of these blocks is unknown.
   The 8 byte blocks are one of the following values. They are found in this order, but sometimes slightly mixed up.
   No value is ever repeated in an inner block. All inner blocks contain the same list of values, in the same order.
   - 0x52531102-8A5F5207
   - 0x52541105-5C56193F
   - 0x52561102-DB786CB9
   - 0x52579101-DF4736E3
   - 0x52580101-05A01302
   - 0x525A1102-FB6EEC34
   - 0x525B1102-41F5A2B1
   - 0x52480102-C2A64F8C
   - 0x5300130E-1411C4EB
   - 0x5300130E-FA7ABA8A
   - 0x5300130E-54787C22
   - 0x5300130E-3B01A82E
   - 0x5300130E-F7EB37A0
   - 0x5300130E-FE45521E
   - 0x5300130E-368DA23D
   - 0x5300130E-B4DDB76D

   (Rest of the Mystery Block is unknown. Mix of 0xEDEDEDED, 1.0 and 0.75, and hashes?)

(Data Block)
For each submesh:
   (Strip Block)
   List of 2 byte indices. Each strip is terminated with 0xFFFF.
   
   (Vertex Data Block)
   See "Vertex data" below.
```

### Shaders

| Hash | Name | Description |
| ---------- | ---- | ----|
|  616457829 | simpsons_aa                    | |
|  370176742 | simpsons_aa_col                | |
|  494099328 | simpsons_aa_row                | |
| 4204451511 | simpsons_chocolate             | Used for the chocolate rivers in Land of Chocolate. |
| 3450081058 | simpsons_edge                  | Post-processing edge detection. |
| 2947266146 | simpsons_edgeAA                | |
| 4214712379 | simpsons_flipbook              | |
| 1833805541 | simpsons_projtex               | |
|  103326086 | simpsons_rigid                 | Single palette lookup texture. |
| 3052503966 | simpsons_rigid_dualtextured    | |
| 1913811202 | simpsons_rigid_dualtextured_uv | |
| 3408801425 | simpsons_rigid_gloss           | Gloss texture lookup. |
| 3052993522 | simpsons_rigid_multitone       | Tone lookup texture and an overlay texture. |
| 2345721244 | simpsons_rigid_normalmap       | Texture and a normal map. |
| 2566618050 | simpsons_rigid_textured        | Single texture lookup. |
| 1551361698 | simpsons_skin                  | Single palette lookup texture. |
| 3487979906 | simpsons_skin_dualtextured     | |
| 2866759198 | simpsons_skin_dualtextured_uv  | |
| 2596055507 | simpsons_skin_flipbook         | |
| 3120040365 | simpsons_skin_gloss            | Gloss texture lookup. |
| 2084877734 | simpsons_skin_textured         | Single texture lookup. |
| 2049395932 | simpsons_sky                   | Used for skybox materials. |
|  617769830 | simpsons_uv                    | |
| 3879590297 | simpsons_vfx_rigid_textured    | |

### Vertex data

| Entry size  | Position (12 bytes) | Normal (4 bytes) | Tangent (4 bytes) | ??? (20 bytes) | Color (4 bytes) | UV0 (8 bytes) | UV1 (8 bytes) |
| ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- | ------------- |
| 24 bytes  | ✔️ |  |  |  | ✔️ | ✔️ |  |
| 28 bytes  | ✔️ | ✔️ |  |  | ✔️ | ✔️ |  |
| 36 bytes  | ✔️ | ✔️ |  |  | ✔️ | ✔️ | ✔️ |
| 40 bytes  | ✔️ | ✔️ | ✔️ |  | ✔️ | ✔️ | ✔️ |
| 48 bytes  | ✔️ | ✔️ |  | ✔️ | ✔️ | ✔️ |  |
| 56 bytes  | ✔️ | ✔️ |  | ✔️ | ✔️ | ✔️ | ✔️ |

### Position

> [!NOTE]  
> Renderware uses a right-handed coordinate system, with +Y being up.

Stored as 3 4-byte floats, in the order of X, Y, Z.

### Normal

Normals are packed into a 4-byte value. 
- 10 bits - Two's Complement Z Normal. (1 bit for sign, 9 bits for value. If sign is 1, result is value - 512)
- 11 bits - Two's Complement Y Normal. (1 bit for sign, 10 bits for value. If sign is 1, result is value - 1024)
- 11 bits - Two's Complement X Normal. (1 bit for sign, 10 bits for value. If sign is 1, result is value - 1024)

C# code for extracting the normal vector components:
```cs
var nZ = (normalContainer & 0xFFC00000) >> 22;
var nY = (normalContainer & 0x003FF800) >> 11;
var nX = (normalContainer & 0x000007FF);

if ((nZ & 512) != 0)
{
	nZ &= 511;
	nZ -= 512;
}

if ((nY & 1024) != 0)
{
	nY &= 1023;
	nY -= 1024;
}

if ((nX & 1024) != 0)
{
	nX &= 1023;
	nX -= 1024;
}

var fnX = nX / 1023f;
var fnY = nY / 1023f;
var fnZ = nZ / 511f;

vertex.Normal = new Vector3(fnX, fnY, fnZ);
```

### Tangent

Similar to normals, except X uses 11 bits, Y uses 12 bits, and Z uses 9 bits.

C# code for extracting the tangent vector components:
```cs
var tZ = (tangentContainer & 0b11111111100000000000000000000000) >> 23;
var tY = (tangentContainer & 0b00000000011111111111100000000000) >> 11;
var tX = (tangentContainer & 0b00000000000000000000011111111111);

if ((tZ & 256) != 0)
{
	tZ &= 255;
	tZ -= 256;
}

if ((tY & 2048) != 0)
{
	tY &= 2047;
	tY -= 2048;
}

if ((tX & 1024) != 0)
{
	tX &= 1023;
	tX -= 1024;
}

vertex.Tangent = new Vector3(tX / 1023f, tY / 2047f, tZ / 255f);
```

### ???

No idea. Uses 20 bytes.

### Color

Stored as 4 bytes, as RGBA.

### UV

Stored as two 4-byte floats, X and 1 - Y.