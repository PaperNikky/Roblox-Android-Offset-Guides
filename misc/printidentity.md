# PrintIdentity

search string `Current identity is %d`, first xref will be it:

```asm

.rodata:00000000005C2398 aCurrentIdentit db 'Current identity is %d',0
.rodata:00000000005C2398                                         ; DATA XREF: sub_45C82DC:loc_45C8347↓o

```

so the offset is 0x45C82DC
