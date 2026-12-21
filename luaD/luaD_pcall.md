# luaD_pcall

find string `_VERSION`, first xref decompile it

```c
sub_230AF83(a1, a2: 4294957294LL, a3: "_VERSION");
  sub_457F9FF(a1, a2: "ipairs", a3: sub_457FA51, a4: sub_457F984);
  sub_457F9FF(a1, a2: "pairs", a3: sub_457FA99, a4: sub_24A7362);
  sub_230BE2B(a1, a2: (__int64)sub_457FADF, a3: "pcall", a4: 0, a5: (__int64)sub_457FB15);
```

find first string pcall after _VERSION, rva in second arg, double click it

```c
__int64 __fastcall sub_457FADF(__int64 a1)
{
  sub_2470B57(a1, a2: 1);
  return sub_2470B85(
           a1,
           a2: (unsigned int)((*(_QWORD *)(a1 + 96) - *(_QWORD *)(a1 + 88)) >> 4) - 1,
           a3: 0xFFFFFFFFLL,
           a4: 0);
}
```

return rva in the function, double click

```c
  if ( a4 != 0 )
    v9 = *(_QWORD *)(a1 + 88) + 16LL * a4 - v8 - 16;
  else
    v9 = 0;
  v10 = sub_23FDBB9(a1, a2: sub_343332A, a3: &v16, a4: v16 - v8, a5: v9); // this
  v11 = *(_QWORD *)(a1 + 56);
  v12 = *(_QWORD *)(a1 + 96);
  if ( *(_QWORD *)(v11 + 16) < v12 )
    *(_QWORD *)(v11 + 16) = v12;
  if ( v10 != 0 || (v15 = *(unsigned __int8 *)(a1 + 3), v13 = 0xFFFFFFFF, v15 != 1) && v15 != 6 && v15 != 127 )
  {
    *(_BYTE *)(v11 + 44) &= ~2u;
    return (*(unsigned int (__fastcall **)(__int64, _QWORD))(v7 + 32))(a1, a2: v10);
  }
  return v13;
```

double click first rva in the whole function (theres only two), and that rva that you double clicked is the luaD_pcall, so offset is 0x23FDBB9
  
