# luaS_hash/luaS_resize

take luaS_buffinish (i have (guide)[https://github.com/PaperNikky/Roblox-Android-Offset-Guides/blob/main/luaS/luaS_buffinish_newlstr.md] on it) and just decompile it

```c
__int64 __fastcall sub_24C05FB(__int64 a1, __int64 a2)
{
  const void *v3; // r12
  size_t v4; // r15
  int v5; // r14d
  __int64 v6; // r13
  signed int v7; // eax
  __int64 i; // rbx
  __int64 v9; // rax
  __int64 v10; // rcx
  unsigned int v11; // esi
  unsigned int v12; // eax
  __int64 v15; // [rsp+8h] [rbp-38h]
  __int64 v16; // [rsp+10h] [rbp-30h]

  v3 = (const void *)(a2 + 24);
  v4 = *(unsigned int *)(a2 + 20);
  v5 = sub_230A9AC(a1: a2 + 24, a2: v4); // <-- luaS_hash
  v16 = a1;
  v6 = *(_QWORD *)(a1 + 72);
  if ( (_BYTE)word_7249460 != 0 )
    v7 = (unsigned int)(*(_DWORD *)(v6 + 80) + v5 * *(_DWORD *)(v6 + 96)) >> *(_BYTE *)(v6 + 84);
  else
    v7 = v5 & (*(_DWORD *)(v6 + 72) - 1);
  v15 = v7;
  for ( i = *(_QWORD *)(*(_QWORD *)(v6 + 88) + 8LL * v7); i != 0; i = *(_QWORD *)(i + 8) )
  {
    if ( *(_DWORD *)(i + 20) == (_DWORD)v4 && memcmp(s1: (const void *)(i + 24), s2: v3, n: v4) == 0 )
    {
      if ( (*(_BYTE *)i & 0xB ^ *(_BYTE *)(v6 + 68) & 3) == 3 )
        *(_BYTE *)i ^= 3u;
      return i;
    }
  }
  i = a2;
  *(_DWORD *)(a2 + 16) = v5;
  *(_BYTE *)(a2 + v4 + 24) = 0;
  *(_WORD *)(a2 + 6) = 0x8000;
  v9 = *(_QWORD *)(v6 + 88);
  v10 = *(_QWORD *)(v9 + 8 * v15);
  *(_QWORD *)(a2 + 8) = v10;
  *(_QWORD *)(v9 + 8 * v15) = a2;
  v11 = *(_DWORD *)(v6 + 72);
  v12 = *(_DWORD *)(v6 + 76) + 1;
  *(_DWORD *)(v6 + 76) = v12;
  if ( v12 > v11 && (int)v11 < 0x40000000 )
  {
    LOBYTE(v10) = v12 <= v11;
    sub_230A63D(a1: v16, a2: 2 * v11, a3: v15, a4: v10); // <-- luaS_resize
  }
  return i;
}
```

first rva is luaS_hash, last is luaS_resize
