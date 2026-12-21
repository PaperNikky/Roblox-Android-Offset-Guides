# luaV_tonumber 

string `field '%s' missing in date table` first xref decompile

```c
  if ( sub_248A3EA(a1: v6 - 16, a2: v13) != 0 ) // <-- luaV_tonumber
  {
    v11 = *(_QWORD *)(a1 + 96);
    v7 = (double *)(v11 - 16);
    if ( *(_DWORD *)(v11 - 4) != 3 )
    {
      v7 = (double *)sub_248A3EA(a1: v7, a2: v13); // <-- luaV_tonumber
      if ( v7 == nullptr )
      {
        a3 = 0;
        goto LABEL_7;
      }
    }
    goto LABEL_6;
  }
  if ( a3 < 0 )
    sub_344A20A(a1, a2: (unsigned int)"field '%s' missing in date table", a3: v4, a4: v8, a5: v9, a6: v10);
LABEL_7:
  *(_QWORD *)(a1 + 96) -= 16LL;
  return (unsigned int)a3;
```

sub above it is the luaV_tonumber
