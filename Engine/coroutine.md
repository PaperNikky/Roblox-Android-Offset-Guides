So basically this wont be specific cuz they're all found with one string, search for string `isyieldable`, .data xref

```asm
.rodata:0000000000481602 aIsyieldable    db 'isyieldable',0      ; DATA XREF: .data.rel.ro:0000000006DCFF40↓o
```
so basically the only xref, go to it

```asm
.data.rel.ro:0000000006DCFEF0 off_6DCFEF0     dq offset aCreate_0     ; DATA XREF: sub_230C370+11↑o
.data.rel.ro:0000000006DCFEF0                                         ; "create"
.data.rel.ro:0000000006DCFEF8                 dq offset sub_4580E5B
.data.rel.ro:0000000006DCFF00                 dq offset aRunning_1    ; "running"
.data.rel.ro:0000000006DCFF08                 dq offset sub_4580E97
.data.rel.ro:0000000006DCFF10                 dq offset aStatus       ; "status"
.data.rel.ro:0000000006DCFF18                 dq offset sub_4580EBD
.data.rel.ro:0000000006DCFF20                 dq offset aWrap_0       ; "wrap"
.data.rel.ro:0000000006DCFF28                 dq offset sub_4580F24
.data.rel.ro:0000000006DCFF30                 dq offset aYield        ; "yield"
.data.rel.ro:0000000006DCFF38                 dq offset sub_4580F5B
.data.rel.ro:0000000006DCFF40                 dq offset aIsyieldable  ; "isyieldable"
.data.rel.ro:0000000006DCFF48                 dq offset sub_4580F6C
.data.rel.ro:0000000006DCFF50                 dq offset aFinally      ; "finally"
.data.rel.ro:0000000006DCFF58                 dq offset sub_4580F9B
```

there they are, coroutine.create = 0x4580E5B rest is pretty understandable
