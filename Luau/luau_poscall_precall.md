# luau_poscall/luau_precall

string `cannot resume dead coroutine` first xref decompile

```c
__int64 __fastcall sub_35376F1(__int64 a1, __int64 a2)
{
  __int64 v2; // r14
  __int64 result; // rax
  char v5; // cl
  __int64 v6; // rax
  __int64 v7; // rcx

  v2 = a2;
  if ( *(_BYTE *)(a1 + 3) != 0 )
    goto LABEL_5;
  if ( *(_QWORD *)(a1 + 32) == a2 )
    sub_2847AA8(a1, a2: "cannot resume dead coroutine");
  result = sub_245B8E1(a1, a2: a2 - 16, a3: 0xFFFFFFFFLL); // <-- luau_precall
  v5 = *(_BYTE *)(a1 + 3);
  if ( v5 == 127 )
  {
    v2 = *(_QWORD *)(a1 + 32);
    goto LABEL_5;
  }
  if ( (_DWORD)result == 0 )
  {
    *(_DWORD *)(*(_QWORD *)(a1 + 48) + 44LL) |= 1u;
    if ( v5 == 0 )
      return sub_3537C37(a1, a2: 0); // <-- luau_poscall
LABEL_5:
    *(_BYTE *)(a1 + 3) = 0;
    v6 = *(_QWORD *)(a1 + 48);
    v7 = **(_QWORD **)(v6 + 16);
    if ( *(_BYTE *)(v7 + 3) != 0 && *(_QWORD *)(v7 + 32) == 0 )
      sub_24CBDCF(a1, a2: v2);
    else
      *(_QWORD *)(a1 + 32) = *(_QWORD *)v6;
    return sub_3537C37(a1, a2: 0);
  }
  return result;
}
```

basically rva under string is luau_precall and then after that sub_ theres rva in if statement which is luau_poscall
