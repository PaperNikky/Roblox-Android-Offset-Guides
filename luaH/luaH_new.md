# luaH_new

string `size out of range` first xref decompile it

```c
  if ( v2 < 0 )
    sub_344A15B(a1, a2: 1, a3: "size out of range");
  v3 = v2;
  v4 = *(_QWORD *)(a1 + 88);
  if ( v4 + 16 != (_QWORD)&unk_78C820 && (unsigned __int64)(v4 + 16) < *(_QWORD *)(a1 + 96) )
  {
    v5 = *(_DWORD *)(v4 + 28);
    sub_230BA65(a1, a2: v3, a3: 0);
    if ( v5 > 0 && v3 != 0 )
    {
```

string over if statement where variable gets compared to > 0 and != gets checked if its not zero, above that the double click the rva

in the very end find the last rva that takes result = of the sub_ that sub_ is the luaH_new

```c
    v7 = *(_QWORD *)(a1 + 96);
  }
  result = sub_230A359(a1, a2, a3);
  *(_QWORD *)v7 = result;
  *(_DWORD *)(v7 + 12) = 6;
  *(_QWORD *)(a1 + 96) += 16LL;
  return result;
```
