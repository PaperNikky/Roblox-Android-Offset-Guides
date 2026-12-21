# luaS_buffinish/luaS_newlstr

string `" function "`, specifically with spaces (no quotes) on start and on end, first xref decompile

```c
        sub_2405A50(a1: &v25, a2: " function ", a3: 10);
        v14 = v21;
        v15 = strlen(s: v21);
        sub_2405A50(a1: &v25, a2: v14, a3: v15);
      }
      v16 = v25;
      if ( v26 == (__int64 *)v25 )
      {
        sub_344A484(a1: &v25, a2: 1, a3: 0xFFFFFFFFLL);
        v16 = v25;
      }
      v25 = v16 + 1;
      *v16 = 10;
    }
  }
  sub_2405A9E(a1: &v25);
  return _stack_chk_guard;
```

last sub before return _stack_chk double click

```c
  if ( *a1 == a1[1] )
    result = sub_24C05FB(a1: v2, a2: v3); // luaS_buffinish
  else
    result = sub_230A860(a1: v2, a2: v3 + 24, a3: *a1 - (v3 + 24)); // luaS_newlstr
  *(_QWORD *)(v4 - 16) = result;
  *(_DWORD *)(v4 - 4) = 5;
  return result;
```

two of the last subs are the luaS's, 
