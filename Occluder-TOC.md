# Occluder TOC (.occ.toc)

## File Format
```
4 bytes - Magic ("octc")
uint - version
uint - numOccluders
int - Offset to EARS::Framework::Modules::OccluderTocEntry[numOccluders]
```

## EARS::Framework::Modules::OccluderTocEntry
```
int - GUID
int - Offset to EARS::Framework::Modules::Occluder
int - Unknown (always 1?)
```

## EARS::Framework::Modules::Occluder
```
4 bytes - Magic ("occl")
uint - Version
byte - type
byte - showContainedObjects
byte - Inverted
byte - invertedActiveFaces
(possibly more? there's an 0x01 after invertedActiveFaces)
(Padding to 8 byte alignment)
EARS::Framework::Modules::OccluderAABB - aabb
```

## EARS::Framework::Modules::OccluderAABB
```
float[4] - vmin
float[4] - vmax
```
