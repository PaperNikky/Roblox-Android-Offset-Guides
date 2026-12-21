# luaH_getn

find string `table or string expected`, first and only xref, decompile

```c
__int64 __fastcall sub_458010D(__int64 a1)
{
  unsigned __int64 v2; // rax
  unsigned int v3; // eax

  v2 = *(_QWORD *)(a1 + 88);
  if ( (_UNKNOWN *)v2 == &unk_78C820 || v2 >= *(_QWORD *)(a1 + 96) || (unsigned int)(*(_DWORD *)(v2 + 12) - 5) >= 2 )
    sub_344A15B(a1, a2: 1, a3: "table or string expected");
  v3 = sub_2472F03(a1, a2: 1);
  sub_2311BE7(a1, a2: v3);
  return 1;
}
```

v_ under the string, double click dat

```c
  switch ( v2[3] )
  {
    case 5:
      return *(unsigned int *)(*(_QWORD *)v2 + 20LL);
    case 6:
      return sub_23137C5(a1: *(_QWORD *)v2);
    case 8:
    case 0xA:
      return *(unsigned int *)(*(_QWORD *)v2 + 4LL);
    default:
      return v3;
  }
```

in there the last sub_ in case 6 is the luaH_getn
