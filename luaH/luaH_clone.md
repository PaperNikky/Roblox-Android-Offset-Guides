# luaH_clone

string `table has a protected metatable` second xref decompile

```c
__int64 __fastcall sub_4581FD1(__int64 a1)
{
  sub_246ADCD(a1, a2: 1, a3: 6);
  if ( (unsigned int)sub_246AE00(a1, a2: 1, a3: "__metatable") != 0 )
    sub_344A15B(a1, a2: 1, a3: "table has a protected metatable");
  sub_2403670(a1, a2: **(_QWORD **)(a1 + 88));
  sub_249C68C(a1);
  return 1;
}
```

rva right under the string is the luaH_clone, so the offset is 0x2403670
