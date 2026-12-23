# luaL_sandbox/luaL_openlibs

string `=config` first xref decompile

```c
  v9 = sub_2363657(a1: (__int64 (__fastcall *)(__int64, _QWORD, _QWORD, __int64))sub_466BEE8, a2: 0);
  sub_466BCFF(a1: v9);
  sub_466BDB4(a1: v9);
  v10 = a2 + 1;
  v11 = *a2 >> 1;
  if ( (*a2 & 1) != 0 )
  {
    v10 = *((unsigned __int8 **)a2 + 2);
    v11 = *((_QWORD *)a2 + 1);
  }
  if ( (unsigned int)sub_245547A(a1: v9, a2: "=config", a3: v10, a4: v11, a5: 0) != 0 )
```

second rva in that function is the luaL_openlibs, where third one is luaL_sandbox
