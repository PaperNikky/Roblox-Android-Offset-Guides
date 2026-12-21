# luaV_tryfuncTM

string `cannot resume dead coroutine` first xref decompile

```c
  if ( *(_QWORD *)(a1 + 88) == a2 )
    sub_27FF072(a1, a2: "cannot resume dead coroutine", a3, a4, a5, a6, a7, a8, a9, a10, a11, a12, a13, a14, a15: v20);
  result = sub_2402D16(a1, a2: a2 - 16, a3: 0xFFFFFFFFLL);
```

right after the string there's an rva, DOUBLE CLICK

```c
  unsigned __int64 v26; // rdx

  if ( *((_DWORD *)a2 + 3) != 7 )
    sub_247513A(a1, a2); // <-- luaV_tryfuncTM
  v6 = *a2;
  v7 = *(_QWORD *)(a1 + 56);
  if ( v7 == *(_QWORD *)(a1 + 104) )
  {
    v8 = sub_246B9B0(a1);
  }
  else
  {
```

first actual rva in that function IS the luaV_tryfuncTM
