# luaM_newgco_

take luaH_clone offset and decompile it

```c
  _DWORD *v16; // rax
  void (__fastcall *v17)(__int64, __int64, _QWORD, __int64, _QWORD, _QWORD, int); // rax
  __int64 v19; // rcx
  __int64 v20; // rcx

  v5 = a3;
  v8 = *(_QWORD *)(a1 + 72);
  if ( (unsigned __int64)(a2 - 1) > 0x3FF || (v9 = *((char *)&unk_7249488 + a2 + 160)) < 0 )
  {
    v16 = (_DWORD *)sub_3434379(a1, a2: v8 + 808, a3: (unsigned int)(a2 + 64), a4: (unsigned int)a2, a5: 1);
    v5 = a3;
    v16[12] -= v16[9];
    v13 = (__int64)(v16 + 16);
    ++v16[13];
```

literally first sub_ in the luaH_clone is luaM_newgco_
