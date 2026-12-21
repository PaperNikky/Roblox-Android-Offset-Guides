# luaD_rawrunprotected

string `=config`, first xref decompile

```c
  if ( (unsigned int)sub_23FC8A8(a1: v9, a2: "=config", a3: v10, a4: v11, a5: 0) != 0 )
```

you'll be put here, just double click the first sub_ that calls the =config which in my case is sub_23FC8A8

inside of it find string `not enough memory` and right above it will be the luaD_rawrunprotected

```c
  v20 = 0;
  if ( (unsigned int)sub_230A1EC(a1, a2: sub_3436C02, a3: v15) == 4 ) // <-- rva that does the call of luau_load (sub_3436C02 is luau load, there's two luau loads, one is wrapper (the function that you're inside of right now) and other is the second arg of luaD_rawrunprotected) is the luaD_rawrunprotected
  {
    v11 = 1;
    sub_230B823(a1, a2: "not enough memory", a3: 17); // <-- look for this 
  }
  else
  {
    v11 = v20;
  }
  sub_23FDFC0(a1: &v15[3]);
  sub_23FDFEC(a1: v15);
  if ( (_BYTE)word_72499F8 != 0 )
    *((_BYTE *)v8 + 69) = v14;
  else
    *v8 = v13;
  return v11;
  ```

  so the offset is 0x230A1EC
