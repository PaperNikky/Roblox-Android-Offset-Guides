# luaL_addvalue/luaL_errorL/luaL_typename/luaL_addlstring

string `invalid value (%s) at index %d in table for 'concat'` first xref decompile

```c
__int64 __fastcall sub_24D9841(__int64 a1, __int64 a2, unsigned int a3, __int64 a4)
{
  __int64 v7; // rax
  __int64 v8; // rcx
  int v10; // eax
  int v11; // eax
  int v12; // r8d
  int v13; // r9d

  if ( a4 != 0 && a3 - 1 < *(_DWORD *)(a4 + 8) )
  {
    v7 = *(_QWORD *)(a4 + 24);
    v8 = 16LL * (int)(a3 - 1);
    if ( *(_DWORD *)(v7 + v8 + 12) == 5 )
      return sub_245E498(a1: a2, a2: *(_QWORD *)(v8 + v7) + 24LL, a3: *(unsigned int *)(*(_QWORD *)(v8 + v7) + 20LL)); // luaL_addlstring
  }
  v10 = sub_245847A(a1, a2: 1, a3); // lua_rawgeti (unrelated)
  if ( v10 != 3 && v10 != 5 )
  {
    v11 = sub_24F200B(a1, a2: 0xFFFFFFFFLL); // luaL_typename
    sub_35463CD( // luaL_errorL
      a1,
      a2: (unsigned int)"invalid value (%s) at index %d in table for 'concat'", 
      a3: v11,
      a4: a3,
      a5: v12,
      a6: v13);
  }
  return sub_24C82E4(a1: a2); // luaL_addvalue
}
```
firt return rva in the luaL_addlstring

sub that has the string as second arg is luaL_errorL

right above luaL_errorL is the luaL_typename

last return is luaL_addvalue
