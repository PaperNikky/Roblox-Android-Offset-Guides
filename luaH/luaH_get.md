# luaH_get

string `newproxy` first data xref

```asm
.rodata:00000000004D786D aNewproxy       db 'newproxy',0         ; DATA XREF: .data.rel.ro:0000000006DCFE10↓o
```

find "+rawget"

```asm
.data.rel.ro:0000000006DCFE10                 dq offset aNewproxy     ; "newproxy"
.data.rel.ro:0000000006DCFE18                 dq offset sub_457FE9B
.data.rel.ro:0000000006DCFE20                 dq offset aPrint_1      ; "print"
.data.rel.ro:0000000006DCFE28                 dq offset sub_457FF54
.data.rel.ro:0000000006DCFE30                 dq offset aRawequal     ; "rawequal"
.data.rel.ro:0000000006DCFE38                 dq offset sub_4580022
.data.rel.ro:0000000006DCFE40                 dq offset aRawget       ; "rawget"
.data.rel.ro:0000000006DCFE48                 dq offset sub_458006A
```

double click the sub_ under "rawget" so in my case sub_458006A and decompile

```c
__int64 __fastcall sub_458006A(__int64 a1)
{
  sub_246ADCD(a1, a2: 1, a3: 6);
  sub_2470B57(a1, a2: 2);
  sub_230B9C8(a1, a2: 2);
  sub_230B8D5(a1, a2: 1);
  return 1;
}
```

double click the last rva above return 1

in there the last rva will be the luaH_get

```c
    v5 = *(_QWORD *)(a1 + 96);
    v6 = 16LL * (unsigned int)a2 + *(_QWORD *)(a1 + 88) - 16;
    v7 = (__int64 *)&unk_78C820;
    if ( v6 < v5 )
      v7 = (__int64 *)v6;
  }
  *(_OWORD *)(*(_QWORD *)(a1 + 96) - 16LL) = *(_OWORD *)sub_230B2ED(a1: *v7, a2: (unsigned __int64 *)(v5 - 16));
  return *(unsigned int *)(*(_QWORD *)(a1 + 96) - 4LL);
```

so the offset is 0x230B2ED
