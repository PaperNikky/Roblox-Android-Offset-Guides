# luaH_set

string `setmetatable` first data xref 

```asm
.data.rel.ro:0000000006DCFE40                 dq offset aRawget       ; "rawget"
.data.rel.ro:0000000006DCFE48                 dq offset sub_458006A
.data.rel.ro:0000000006DCFE50                 dq offset aRawset       ; "rawset"
.data.rel.ro:0000000006DCFE58                 dq offset sub_45800B5
.data.rel.ro:0000000006DCFE60                 dq offset aRawlen       ; "rawlen"
.data.rel.ro:0000000006DCFE68                 dq offset sub_458010D
.data.rel.ro:0000000006DCFE70                 dq offset aSelect_1     ; "select"
.data.rel.ro:0000000006DCFE78                 dq offset sub_458016E
.data.rel.ro:0000000006DCFE80                 dq offset aSetfenv      ; "setfenv"
.data.rel.ro:0000000006DCFE88                 dq offset sub_4580219
.data.rel.ro:0000000006DCFE90                 dq offset aSetmetatable ; "setmetatable"
.data.rel.ro:0000000006DCFE98                 dq offset sub_45802EC
```

look above the setmetatable, double click rva under "rawset"

```c
__int64 __fastcall sub_45800B5(__int64 a1)
{
  sub_246ADCD(a1, a2: 1u, a3: 6u);
  sub_2470B57(a1, a2: 2);
  sub_2470B57(a1, a2: 3);
  sub_230B9C8(a1, a2: 3);
  sub_23116CD(a1, a2: 1);
  return 1;
}
```

last rva above return 1, double click that

now in there scroll to the end and find

```c
  }
  v16 = *v15;
  if ( *(_BYTE *)(*v15 + 4) != 0 )
    sub_3435881(
      (__int64)a1,
      a2: a7,
      a3: a8,
      a4: a9,
      a5: a10,
      a6: a11,
      a7: a12,
      a8: a13,
      a9: a14,
      a10: v16,
      a11: a3,
      a12: a4,
      a13: a5,
      a14: a6);
  v17 = a1[12];
  *(_OWORD *)sub_231179F(a1, a2: v16, a3: v17 - 32) = *(_OWORD *)(v17 - 16);
  v18 = a1[12];
  if ( *(int *)(v18 - 4) >= 5 )
  {
    v19 = *v15;
    v20 = *(_BYTE *)*v15;
  ```

rva under 14 args function (ida shows 14 its NOT actually 14) and above >=5, thats luaH_set
