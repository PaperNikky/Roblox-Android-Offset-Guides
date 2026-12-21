# luaH_getp

string `CyclicDependencyIndexError` first and only xref decompile it

```c
  if ( a2 - 1 >= 0xFFFFD8F0 )
    v2 = ((*(_QWORD *)(a1 + 96) - *(_QWORD *)(a1 + 88)) >> 4) + a2 + 1;
  sub_2312E4C(a1, a2: 4294957296LL, a3: &unk_730A340, a4: 0);
  v4 = *(_QWORD *)(a1 + 96);
  if ( (_UNKNOWN *)(v4 - 16) != &unk_78C820 && *(_DWORD *)(v4 - 4) == 0 )
  {
    *(_QWORD *)(a1 + 96) = v4 - 16;
    sub_230BA65(a1, a2: 0, a3: 0);
    sub_230BE2B(a1, a2: sub_45C7A3A, a3: "CyclicDependencyIndexError", a4: 0, a5: 0);
    sub_230AF83(a1, a2: 4294967294LL, a3: "__index");
  ```

  sub_ that has 4294957296LL as second xref and is one line above if statement with == 0, double click that

in there scroll to the veryyy end and the last rva is the luaH_getp

```c
    v22 = *(_OWORD **)(a1 + 96);
    v23 = &unk_78C820;
    if ( 16 * (unsigned __int64)(unsigned int)a2 + *(_QWORD *)(a1 + 88) - 16 < (unsigned __int64)v22 )
      v23 = (_QWORD *)(16LL * (unsigned int)a2 + *(_QWORD *)(a1 + 88) - 16);
  }
  *v22 = *(_OWORD *)sub_23117F1(a1: *v23, a2: a3, a3: a4); // this
  v24 = *(_QWORD *)(a1 + 96);
  *(_QWORD *)(a1 + 96) = v24 + 16;
  return *(unsigned int *)(v24 + 12);
```

so the offset is 0x23117F1
