# luaM_visitpage

take luaM_visitgco offset, decompile it

```c
__int64 __fastcall sub_3434C04(__int64 a1, __int64 a2, __int64 a3)
{
  __int64 v5; // r15
  __int64 v6; // rdi
  __int64 v7; // r12
  __int64 v8; // rdi
  __int64 v9; // r12
  __int64 v10; // r15
  __int64 i; // r12
  __int64 result; // rax
  __int64 v13; // rdi
  __int64 v14; // r13

  v5 = *(_QWORD *)(a1 + 72);
  v6 = *(_QWORD *)(v5 + 808);
  if ( v6 != 0 )
  {
    do
    {
      v7 = *(_QWORD *)(v6 + 8);
      sub_3434B70(a1: v6, a2, a3); // <-- luaM_visitpage
      v6 = v7;
    }
    while ( v7 != 0 );
  }
  v8 = *(_QWORD *)(v5 + 1200);
  if ( v8 != 0 )
  {
    do
    {
      v9 = *(_QWORD *)(v8 + 8);
      sub_3434B70(a1: v8, a2, a3); // <-- luaM_visitpage
      v8 = v9;
    }
    while ( v9 != 0 );
  }
  v10 = v5 + 11712;
  for ( i = 0; i != 8; ++i )
  {
    result = 336 * i;
    v13 = *(_QWORD *)(v10 + 336 * i + 320);
    if ( v13 != 0 )
    {
      do
      {
        v14 = *(_QWORD *)(v13 + 8);
        result = sub_3434B70(a1: v13, a2, a3); // <-- luaM_visitpage
        v13 = v14;
      }
      while ( v14 != 0 );
    }
  }
  return result;
}
```

basically one sub_ called three times, and all of em are luaM_visitpage
