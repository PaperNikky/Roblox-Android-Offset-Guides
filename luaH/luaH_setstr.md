# luaH_setstr

string `foreachi` first data xref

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
```

double click the rva under "pack" and decompile

```c
    while ( v4 != 0 );
  }
  v6 = sub_230A860(a1, a2: "n", a3: 1);
  v7 = sub_230D87A(a1, a2: v3, a3: v6);
  *(double *)v7 = (double)(int)v2;
  *(_DWORD *)(v7 + 12) = 3;
  return 1;
```

rva right under string "n" is the luaH_setstr
