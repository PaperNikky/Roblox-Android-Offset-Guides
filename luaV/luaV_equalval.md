# luaV_equalval

string `index out of range` first xref decompile

```c
     if ( v4 <= 0 )
        sub_344A15B(a1, a2: 3, a3: (int)"index out of range");
    }
  }
  else
  {
    sub_2470B57(a1, a2: 2);
    v4 = 1;
  }
  v5 = *(int **)(a1 + 88);
  v6 = *(_QWORD *)v5;
  if ( v4 > *(_DWORD *)(*(_QWORD *)v5 + 8LL) && *(_UNKNOWN **)(v6 + 24) == &unk_78D1C8 )
    goto LABEL_21;
  if ( v5[7] >= 5 )
  {
    if ( *((_DWORD *)sub_241D274(a1, a2: v5 + 4, a3: 7u) + 3) != 0 )
    {
      while ( 1 )
      {
        v7 = sub_231397B(a1: v6, a2: v4);
        v8 = *((_DWORD *)v7 + 3);
        if ( v8 == 0 )
          goto LABEL_21;
        v9 = *(_QWORD *)(a1 + 88);
        if ( *(_DWORD *)(v9 + 28) == v8 && (unsigned int)sub_24A8CC3(a1, a2: v9 + 16, a3: v7) != 0 ) // <-- look for this
        {
          v11 = a1;
          v12 = (unsigned int)v4;
          goto LABEL_20;
        }
```

basically look for goto LABEL___ after if statement that has v_ == 0, that'll be your luaV_equalval
