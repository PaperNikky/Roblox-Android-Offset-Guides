made by puritynotfound (1520816843898753156, https://discord.com/users/1520816843898753156), so dont throw tomatoes at me

# luau_setfield

string The metatable is locked, first xref decompile
```c
__int64 __fastcall sub_2277F78(__int64 a1, int a2)
{
  sub_2277FB4(a1, s: "The metatable is locked"); /*0x2277f94*/
  return sub_22761F8(a1, a2: a2 - 1, s: "__metatable");
}
```
you'll be put here, the call to sub_22761F8 is luau_setfield
inside of it you'll see the typical setfield shape: resolve index, strlen, intern the key, build a TValue, call the table-set core, then pop the stack
```c
__int64 __fastcall sub_22761F8(__int64 a1, int a2, char *s)
{
  void *v5; // x21
  size_t v6; // x0
  __int64 v7; // x0
  __int64 v8; // x8
  __int64 result; // x0
  __int64 v10; // [xsp+8h] [xbp-18h] BYREF
  int v11; // [xsp+14h] [xbp-Ch]

  if ( a2 < 1 )
  {
    if ( a2 < -9999 )
      v5 = (void *)sub_31B9614(a1);
    else
      v5 = (void *)(*(_QWORD *)(a1 + 56) + 16LL * a2);
  }
  else if ( *(_QWORD *)(a1 + 32) + 16 * (unsigned __int64)(unsigned int)a2 - 16 >= *(_QWORD *)(a1 + 56) )
  {
    v5 = &unk_82AC98;
  }
  else
  {
    v5 = (void *)(*(_QWORD *)(a1 + 32) + 16LL * (unsigned int)a2 - 16);
  }
  v6 = strlen(s);
  v7 = sub_227595C(a1, a2: s, a3: v6); // <-- intern key string
  v8 = *(_QWORD *)(a1 + 56);
  v10 = v7;
  v11 = 5;
  result = sub_22762E4(a1, a2: v5, a3: &v10, a4: v8 - 16); // <-- table set core
  *(_QWORD *)(a1 + 56) -= 16LL; // <-- pop
  return result;
}
```
so the offset is 0x22761F8
