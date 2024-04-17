# Havok Collision Files

The general structure of these files can be found elsewhere.

## EAStorageMeshShape

```
24 bytes - Unknown
int - Vertex Count
8 bytes - Unknown
int - Face Count
168 bytes - Unknown

For each vertex:
   float - X
   float - Y
   float - Z
   4 bytes - Unknown

For each face:
   int - Index 1
   int - Index 2
   int - Index 3
```

## HKBoxShape

```
- hkReferencedObject : 
uint16 - memSizeAndFlags
int16 - referenceCount

- hkShape : 
ulong - userData

- hkBoxShape:
float - Convex Radius
(Padding to 16 byte alignment)
float - X scale
float - Y scale
float - Z scale
float - W scale (unknown)
```

