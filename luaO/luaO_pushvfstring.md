# luaO_pushvfstring

take luaO_pushfstring offset and decompile it

```c
  v16[4] = a5;
  v16[5] = a6;
  v17[2] = v16;
  v17[1] = &a15;
  v17[0] = 0x3000000010LL;
  return sub_3433F87(a1, a2, a3: v17);
```

at the very end there's sub_ which is luaO_pushvfstring
