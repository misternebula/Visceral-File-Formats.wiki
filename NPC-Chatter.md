# NPC Chatter

## `.ctb` - Chatter Bank

```

```

## .`alb` - Alias Bank

```
int16 - Hashes per entry (always 6?)
int16 - Number of entries
int32 - Offset to start of list (usually always 8, aka right after this)

(For each entry)
   int32 - Chatter Bank ID hash
   16 bytes - Unknown.
   int32 - Subtitle hash. (Same as in LH2 files.)
```