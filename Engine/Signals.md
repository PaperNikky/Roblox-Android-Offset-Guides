# DisconnectConnect

string `Function Connection.Disconnect is not safe to call in parallel` first xref is it

```asm
.rodata:00000000004635EC aFunctionConnec db 'Function Connection.Disconnect is not safe to call in parallel',0
.rodata:00000000004635EC                                         ; DATA XREF: sub_257CC30:loc_257CC6B↓o
```

# FireTouchInterest

string `new overlap in different world` first xref decompile

```asm
  if ( a1 == 0 || a2 == 0 || (v5 = *(_QWORD *)(a1 + 512)) != *(_QWORD *)(a2 + 512) )
    sub_6B43DB8(a1: "new overlap in different world");
  if ( a3 == 0 )
```

right above that string there's if statement, at the end of it there's number, press h on it and that's your BasePart (0x200)

