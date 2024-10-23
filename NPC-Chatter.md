# NPC Chatter

## `.ctb` - Chatter Bank

Chatter Bank files define which lines of dialogue can be randomly picked from when certain events happen.

```

```

## .`alb` - Alias Bank

```
int16 - Hashes per entry (always 6?)
int16 - Number of entries
int32 - Offset to start of list (always 8?)

(For each entry)
   int32 - Chatter Bank ID hash
   16 bytes - Unknown.
   int32 - Subtitle hash. (Same as in LH2 files.)
```