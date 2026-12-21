# luaO_str2d

take luaV_tonumber offset, decompile it

```c
_DWORD *__fastcall sub_248A3EA(_DWORD *a1, __int64 a2)
{
  int v2; // eax
  __int64 v5; // [rsp+0h] [rbp-20h]

  v2 = a1[3];
  if ( v2 == 3 )
    return a1;
  if ( v2 != 5 || (unsigned int)sub_2475878(nptr: (char *)(*(_QWORD *)a1 + 24LL)) == 0 )
    return nullptr;
  *(_QWORD *)a2 = v5;
  *(_DWORD *)(a2 + 12) = 3;
  return (_DWORD *)a2;
}
```

only one sub for the whole function, and that sub is the luaO_str2d
