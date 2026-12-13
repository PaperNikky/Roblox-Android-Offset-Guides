# Lua_NewThread

search for string `isyieldable`, first xref

```asm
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
```

double click sub_ under "create"

```c
__int64 __fastcall sub_4580E5B(__int64 a1)
{
  __int64 v2; // rax

  sub_246ADCD(a1, a2: 1, a3: 7);
  v2 = sub_23FA368(a1);
  sub_23FF602(a1, a2: v2, a3: 1);
  return 1;
}
```

v2 will be the Lua_NewThread, it takes one arg

<details>

<summary><b>Click to verify</b></summary>

well it is hard to mess up, but to be sure lets use MacOS build with all named symbols

```c
__int64 __fastcall cocreate(__int64 a1)
{
  __int64 v2; // rax

  luaL_checktype(a1, a2: 1, a3: 8u);
  v2 = lua_newthread(a1);
  lua_xpush(a1, a2: v2, a3: 1);
  return 1;
}
```

as we can see, the v2 IS indeed lua_newthread

and inside of lua_newthread itself it has string "stack overflow", it is v2 so v2 holds return value of lua_newthread itself

</details>
