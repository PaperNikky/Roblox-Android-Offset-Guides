# luaM_new_

take luaS_resize decompile it

```c
__int64 __fastcall sub_230A63D(__int64 a1, int a2, __int64 a3, __int64 a4)
{
  __int64 result; // rax
  _QWORD *v7; // rax
  _QWORD *v8; // r15
  __int64 v9; // r13
  __int64 v10; // rdx
  __int64 i; // rcx
  __int64 v12; // rsi
  __int64 v13; // rdi
  __int64 v14; // r8

  if ( (_BYTE)word_7249460 != 0 )
    return sub_343404A(
             a1,
             (unsigned int)a2,
             a3: *(unsigned int *)(*(_QWORD *)(a1 + 72) + 96LL),
             a4: *(unsigned int *)(*(_QWORD *)(a1 + 72) + 80LL));
  if ( a2 < 0 )
    sub_34342C7(a1);
  v7 = (_QWORD *)sub_230A29F(a1, a2: 8LL * (unsigned int)a2, a3: 0, a4); // <-- luaM_new_
  v8 = v7;
  v9 = *(_QWORD *)(a1 + 72);
  if ( a2 != 0 )
    memset(s: v7, c: 0, n: 8LL * (unsigned int)a2);
```

sub_ that has 0 as third arg, not much to say
