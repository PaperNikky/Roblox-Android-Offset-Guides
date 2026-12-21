# luaO_rawequalKey

string `invalid key to 'next'` first xref decompile

```c
  v12 = (__int64 *)(v11 + 16);
  v13 = v10;
  if ( (unsigned int)sub_24735E7(a1: v11 + 16, a2: v10) != 0 )
  {
    v26 = v11;
    v3 = v13;
  }
  else
  {
    v3 = v10;
    while ( 1 )
    {
      v27 = *(_DWORD *)(v11 + 28);
      if ( v42 >= 5 )
      {
        v15 = v27 & 0xF;
        if ( (_DWORD)v15 == 13 )
        {
          v15 = *v12;
          if ( *v12 == *v3 )
            break;
        }
      }
      if ( (unsigned int)v27 < 0x10 )
        sub_27FF072(
          a1,
          a2: "invalid key to 'next'",
```

first sub directly above that string is the luaO_rawequalKey
