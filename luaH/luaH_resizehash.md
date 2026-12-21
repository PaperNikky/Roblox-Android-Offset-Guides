# luaH_resizehash

it is inlined

```c
            v61 = (const char *)gettablemode(a1: *(_QWORD *)(v4 + 48), a2: v43);
            if ( v61 != nullptr && strchr(__s: v61, __c: 115) != nullptr && v53 < (3 << *(_BYTE *)(v43 + 4)) / 8 )
            {
              v72 = (unsigned __int8 *)v43;
              v73 = v53;
              luaD_rawrunprotected(a1: v4, a2: tableresizeprotected(lua_State *,LuaTable *,int)::CallContext::run);
```

where android has 

```c 
          v61 = (const char *)sub_23107FC(a1: *(_QWORD *)(v23 + 72), a2: v37);
          if ( v61 != nullptr && strchr(s: v61, c: 115) != nullptr && v48 < (3 << *(_BYTE *)(v37 + 7)) / 8 )
          {
            v87 = v37;
            v88 = v48;
            sub_230A1EC(a1: v23, a2: (void (__fastcall *)(__int64, __int64))sub_27A3F7E, a3: (__int64)&v87);
```

sub_27A3F7E is tableresizeprotected

```c
__int64 __fastcall tableresizeprotected(lua_State *,LuaTable *,int)::CallContext::run(__int64 a1, __int64 a2)
{
  return luaH_resizehash(a1, a2: *(_QWORD *)a2, a3: *(_DWORD *)(a2 + 8));
}
```

and android is

```c
__int64 __fastcall sub_27A3F7E(
        __int64 a1,
        __int64 a2,
        __m128 a3,
        __m128 a4,
        __m128 a5,
        __m128 a6,
        __m128 a7,
        __m128 a8,
        __m128 a9,
        __m128 a10,
        __int64 a11,
        __int64 a12,
        __int64 a13,
        __int64 a14)
{
  return sub_343A5A3(
           a1,
           a2: *(_QWORD *)a2,
           a3: (unsigned __int8 *)*(unsigned int *)(*(_QWORD *)a2 + 8LL),
           a4: *(unsigned int *)(a2 + 8),
           a5: a13,
           a6: a14,
           a7: a3,
           a8: a4,
           a9: a5,
           a10: a6,
           a11: a7,
           a12: a8,
           a13: a9,
           a14: a10);
}
```

so technically speaking sub_343A5A3 should be luaH_resizehash which is just a small wrapper for resize, but it is gone, now it just calls resize directly

```c
__int64 __fastcall luaH_resizehash(__int64 a1, __int64 a2, unsigned int a3)
{
  return resize(a1, a2, a3: *(unsigned int *)(a2 + 8), a4: a3);
}
```

but android calls resize directly inside of tableresizeprotected now
