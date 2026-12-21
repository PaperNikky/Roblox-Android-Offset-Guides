# luaT_gettmbyobj

string `'__len' must return a number` first xref decompile

```c
  }
  else
  {
    v10 = sub_241D274(a1, a2: a3, a3: 6u);
  }
  if ( *((_DWORD *)v10 + 3) == 0 )
    sub_3435690(a1, a2: a3, a3: "get length of");
  result = sub_343928B(a1, a2, a3: v10, a4: a3, a5: &unk_78C820);
  if ( *(_DWORD *)(result + 12) != 3 )
    sub_27FF072(
      a1,
      a2: "'__len' must return a number",
```

above get length of string in else there's v10 that holds return value of sub_241D274, it is luaT_gettmbyobj
