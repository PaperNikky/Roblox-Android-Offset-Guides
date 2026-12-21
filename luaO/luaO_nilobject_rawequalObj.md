# luaO_nilobject_/luaO_rawequalObj

string `setmetatable` first data xref

```c
.data.rel.ro:0000000006DCFE30                 dq offset aRawequal     ; "rawequal"
.data.rel.ro:0000000006DCFE38                 dq offset sub_4580022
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

sub under "rawequal" double click that and decompile

```c
__int64 __fastcall sub_4580022(__int64 a1)
{
  unsigned int v2; // eax

  sub_2470B57(a1, a2: 1);
  sub_2470B57(a1, a2: 2);
  v2 = sub_3432EDF(a1, a2: 1, a3: 2);
  sub_24058AA(a1, a2: v2);
  return 1;
}
```

v2 holds return value of lua_rawequal, double click the v2 = sub_

```c
      v8 = (void *)(a1[12] + 16LL * a3);
  }
  else
  {
    v7 = 16LL * (unsigned int)a3;
    v8 = &unk_78C820;
    if ( (unsigned __int64)(v7 + a1[11] - 16) < a1[12] )
      v8 = (void *)(v7 + a1[11] - 16);
  }
  if ( v6 == &unk_78C820 || v8 == &unk_78C820 ) // <-- luaO_nilobject_
    return 0;
  else
    return sub_246AD47(a1: v6); // <-- luaO_rawequalObj
```

there, last return sub_ with 1 arg is the luaO_rawequalObj

3 unk's in the function are luaO_nilobject_
