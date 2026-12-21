# luaH_setp

string `CyclicDependencyNewIndexError` first xref decompile

```c
    sub_230BE2B(a1, a2: sub_45C7A6E, a3: "CyclicDependencyNewIndexError", a4: 0, a5: 0);
    sub_230AF83(a1, a2: 4294967294LL, a3: "__newindex");
    sub_230B823(a1, a2: "The metatable is locked", a3: 23);
    sub_230AF83(a1, a2: 4294967294LL, a3: "__metatable");
    sub_230AEBD(a1, a2: 0xFFFFFFFFLL);
    sub_2312F4E(a1, a2: 4294957296LL, a3: &unk_730A340, a4: 0);
```

rva that has unk_ as third arg, double click that and scroll to the end

```c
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
      a10: v18,
      a11: a3,
      a12: a4,
      a13: a5,
      a14: a6);
  v19 = a1[12];
  *(_OWORD *)sub_2313032(a1, a2: v18, a3, a4: v14) = *(_OWORD *)(v19 - 16);
  v20 = a1[12];
  if ( *(int *)(v20 - 4) >= 5 )
  {
    v21 = *v17;
    v22 = *(_BYTE *)*v17;
    if ( (v22 & 4) != 0 )
    {
      v23 = *(_BYTE **)(v20 - 16);
      if ( (*v23 & 3) != 0 )
      {
        v24 = a1[9];
        if ( *(_BYTE *)(v24 + 70) == 2 )
        {
          sub_343644B(a1: v24, a2: v23);
        }
        else
        {
          *(_BYTE *)v21 = v22 & 0xFB;
          *(_QWORD *)(v21 + 40) = *(_QWORD *)(v24 + 48);
          *(_QWORD *)(v24 + 48) = v21;
        }
        v20 = a1[12];
      }
    }
  }
  result = v20 - 16;
  a1[12] = result;
  return result;
```

under 14 args function there is luaH_setp, and its above >= 5
