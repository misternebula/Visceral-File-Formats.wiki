# Impact Tables (.imb)

## ImpactTableResourceHeader
```cpp
struct __cppobj ImpactTableResourceHeader
{
  unsigned int m_id;
  int16 m_version; // 2 in TSG
  unsigned __int16 m_numImpactTypes;
  unsigned __int16 m_numSurfaceTypes;
  unsigned __int16 m_numVfxGuids;
  unsigned int *m_pMatrixOfGuidIndices; // Changed from an int16 - Matrix this points to is unknown format
  VfxGuid *m_pVfxGuidArray;
  ImpactTypeArrayEntry *m_pImpactTypeArray;
  SurfaceTypeArrayEntry *m_pSurfaceTypeArray;
};
```

## VfxGuid
```cpp
struct __cppobj VfxGuid
{
  EARS::Common::guid128_t m_guid;
  unsigned int m_vfxName[4];
};
```

## ImpactTypeArrayEntry 
```cpp
struct ImpactTypeArrayEntry
{
  unsigned int m_impactTypeID;
  unsigned int m_impactIndex;
};
```

## SurfaceTypeArrayEntry 
```cpp
struct SurfaceTypeArrayEntry
{
  unsigned int m_surfaceTypeID;
  unsigned int m_surfaceIndex;
};
```
