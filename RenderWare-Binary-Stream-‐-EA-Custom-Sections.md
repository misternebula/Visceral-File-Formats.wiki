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