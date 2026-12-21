# luaM_free_/luaM_freegco_

take luaF_freeproto offset and decompile it

```c
__int64 __fastcall sub_246B09D(__int64 a1, __int64 a2, __int64 a3)
{
  __int64 v6; // rsi
  __int64 v7; // rsi
  __int64 v8; // rsi
  __int64 v9; // rsi

  if ( *(_QWORD *)(a2 + 232) != 0 )
    sub_3437062(a1);
  else
    sub_230A725(a1, a2: *(_QWORD *)(a2 + 120), a3: 4LL * *(int *)(a2 + 172), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  sub_230A725(a1, a2: *(_QWORD *)(a2 + 72), a3: 8LL * *(int *)(a2 + 164), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  sub_230A725(a1, a2: *(_QWORD *)(a2 + 112), a3: 16LL * *(int *)(a2 + 168), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  v6 = *(_QWORD *)(a2 + 96);
  if ( v6 != 0 )
    sub_230A725(a1, a2: v6, a3: *(int *)(a2 + 152), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  sub_230A725(a1, a2: *(_QWORD *)(a2 + 88), a3: 24LL * *(int *)(a2 + 184), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  sub_230A725(a1, a2: *(_QWORD *)(a2 + 104), a3: 8LL * *(int *)(a2 + 176), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  v7 = *(_QWORD *)(a2 + 80);
  if ( v7 != 0 )
    sub_230A725(a1, a2: v7, a3: *(int *)(a2 + 172), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_ 
  if ( *(_QWORD *)(a2 + 32) != 0 )
    (*(void (__fastcall **)(__int64, __int64))(*(_QWORD *)(a1 + 72) + 1760LL))(a1, a2);
  v8 = *(_QWORD *)(a2 + 16);
  if ( v8 != 0 )
    sub_230A725(a1, a2: v8, a3: *(int *)(a2 + 188), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_ 
  v9 = *(_QWORD *)(a2 + 192);
  if ( v9 != 0 )
    sub_230A725(a1, a2: v9, a3: 16LL * *(unsigned int *)(a2 + 200), a4: *(_BYTE *)(a2 + 2)); // <-- luaM_free_
  return sub_23FF464(a1, a2, a3: 240, a4: *(unsigned __int8 *)(a2 + 2), a5: a3); // <-- luaM_freegco_
}
```

sub_230A725 is luaM_free_

sub_23FF464 is luaM_freegco_

luaM_free_ is the repeated sub with 4 args, luaM_freegco_ is the last sub with 5 args
