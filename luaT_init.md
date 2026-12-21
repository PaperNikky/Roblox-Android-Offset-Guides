# luaT_init

string `error in error handling` second xref decompile

```c
__int64 __fastcall sub_344CDFB(__int64 a1)
{
  __int64 *v2; // r13
  __int64 v3; // r14
  __int64 v4; // r14
  __int64 v5; // r15
  __int64 v6; // r12
  __int64 v7; // rax
  _BYTE *v8; // rax
  _BYTE *v9; // rax
  __int64 result; // rax

  v2 = *(__int64 **)(a1 + 72);
  sub_344CC76(a1, a2: a1);
  *(_QWORD *)(a1 + 120) = sub_230A359(a1, a2: 0, a3: 2);
  v3 = *(_QWORD *)(a1 + 72);
  *(_QWORD *)(v3 + 1560) = sub_230A359(a1, a2: 0, a3: 2);
  *(_DWORD *)(v3 + 1572) = 6;
  sub_230A63D(a1, a2: 32);
  sub_230A7B4(a1); // <-- luaT_init
  if ( (_BYTE)word_72499A8 != 0 )
  {
    v4 = sub_230A359(a1, a2: 0, a3: 0);
    v5 = sub_230A359(a1, a2: 0, a3: 1);
    v6 = sub_230D87A(a1, a2: v5, a3: *(_QWORD *)(*(_QWORD *)(a1 + 72) + 936LL));
    *(_QWORD *)v6 = sub_230A860(a1, a2: "v", a3: 1);
    *(_DWORD *)(v6 + 12) = 5;
    *(_QWORD *)(v4 + 16) = v5;
    v7 = *(_QWORD *)(a1 + 72);
    *(_QWORD *)(v7 + 19528) = v4;
    *(_DWORD *)(v7 + 19540) = 6;
  }
  v8 = (_BYTE *)sub_230A860(a1, a2: "not enough memory", a3: 17);
  *v8 |= 8u;
  v9 = (_BYTE *)sub_230A860(a1, a2: "error in error handling", a3: 23);
  *v9 |= 8u;
  result = 4 * v2[1];
  *v2 = result;
  return result;
}
```

above string "v" and above that there's word_ which checks if its zero != 0, above that luaT_init is located
