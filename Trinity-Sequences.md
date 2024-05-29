# Trinity Sequences

## File Format

```
Constant magic - 73 65 71 62 ("seqb")
int32 - File format version, is 3 in TSG and GF1.
int32 - ID
Vector4 - LocalToWorld transform.
Vector4 - LocalToWorld rotation.
bool - Kill VFX at end.
128 bytes - Sequence name.
int32 - Sequence size.
float - End time.
int32 - Offset to start of opcodes.

(Rest of file is the list of operations, in the form of:)

int16 - Opcode index.
int16 - Size of operation
Rest of size - Opcode data.

```

