# luaH_clear

string `foreachi` first .data xref, go to it

```asm
.data.rel.ro:0000000006DCFFC0                 dq offset aForeachi     ; "foreachi"
.data.rel.ro:0000000006DCFFC8                 dq offset sub_4581655
.data.rel.ro:0000000006DCFFD0                 dq offset aGetn         ; "getn"
.data.rel.ro:0000000006DCFFD8                 dq offset sub_458172F
.data.rel.ro:0000000006DCFFE0                 dq offset aMaxn         ; "maxn"
.data.rel.ro:0000000006DCFFE8                 dq offset sub_458176A
.data.rel.ro:0000000006DCFFF0                 dq offset aInsert_0     ; "insert"
.data.rel.ro:0000000006DCFFF8                 dq offset sub_4581829
.data.rel.ro:0000000006DD0000                 dq offset aRemove_1     ; "remove"
.data.rel.ro:0000000006DD0008                 dq offset sub_45818DC
.data.rel.ro:0000000006DD0010                 dq offset aSort         ; "sort"
.data.rel.ro:0000000006DD0018                 dq offset sub_45819AD
.data.rel.ro:0000000006DD0020                 dq offset aPack_2       ; "pack"
.data.rel.ro:0000000006DD0028                 dq offset sub_4581A66
.data.rel.ro:0000000006DD0030                 dq offset aUnpack       ; "unpack"
.data.rel.ro:0000000006DD0038                 dq offset sub_458129B
.data.rel.ro:0000000006DD0040                 dq offset aMove_0       ; "move"
.data.rel.ro:0000000006DD0048                 dq offset sub_4581AFD
.data.rel.ro:0000000006DD0050                 dq offset aCreate_0     ; "create"
.data.rel.ro:0000000006DD0058                 dq offset sub_4581CAA
.data.rel.ro:0000000006DD0060                 dq offset aFind         ; "find"
.data.rel.ro:0000000006DD0068                 dq offset sub_4581D67
.data.rel.ro:0000000006DD0070                 dq offset aClear_0      ; "clear"
.data.rel.ro:0000000006DD0078                 dq offset sub_4581EAD
```

look down for "clear" double click sub_ under it (sub_4581EAD) in my case and decompile

```c
__int64 __fastcall sub_4581EAD(__int64 a1)
{
  __int64 v2; // rdx
  __int64 v3; // rcx
  __int64 v4; // rsi
  __int64 v5; // r8
  __int64 v6; // r9
  __m128 v7; // xmm0
  __m128 v8; // xmm1
  __m128 v9; // xmm2
  __m128 v10; // xmm3
  __m128 v11; // xmm4
  __m128 v12; // xmm5
  __m128 v13; // xmm6
  __m128 v14; // xmm7

  sub_246ADCD(a1, a2: 1, a3: 6);
  if ( *(_BYTE *)(**(_QWORD **)(a1 + 88) + 4LL) != 0 )
    sub_3435881(
      a1,
      a2: v7,
      a3: v8,
      a4: v9,
      a5: v10,
      a6: v11,
      a7: v12,
      a8: v13,
      a9: v14,
      a10: v4,
      a11: v2,
      a12: v3,
      a13: v5,
      a14: v6);
  sub_24C0C7E();
  return 0;
}
```
sub_ above return 0 is luaH_clear, so the offset is 0x24C0C7E
