# luaH_setnum

string `wrong number of arguments to 'insert'` first xref decompile

```c
    if ( (_DWORD)v8 != 2 )
      sub_344A20A(a1, a2: (unsigned int)"wrong number of arguments to 'insert'", a3: v3, a4: v4, a5: v5, a6: v6);
    v9 = v7 + 1;
  }
  sub_2483602(a1, a2: 1, a3: v9);
  return 0;
```

rva under it and above return 0, double click

```c
  }
  v17 = *v16;
  if ( *(_BYTE *)(*v16 + 4) != 0 )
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
      a10: v17,
      a11: a3,
      a12: a4,
      a13: a5,
      a14: a6);
  v18 = a1[12];
  *(_OWORD *)sub_23138EA(a1, a2: v17, a3: v14) = *(_OWORD *)(v18 - 16);
  v19 = a1[12];
  if ( *(int *)(v19 - 4) >= 5 )
  {
    v20 = *v16;
```

under function with 14 args and above >=5 is the luaH_setnum, so the offset is 0x23138EA
