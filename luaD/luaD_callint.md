# luaD_callint

string `__init`, last xref decompile

```c
    {
      v27 = *(_QWORD *)(a1 + 88);
      v28 = *(_OWORD **)(a1 + 96);
      *(_QWORD *)(a1 + 96) = v28 + 1;
      *v28 = *(_OWORD *)(v27 + v26);
      v26 += 16;
      --v25;
    }
    while ( v25 != 0 );
  }
  sub_241D300(a1, a2: v21, a3: 0, a4: 0);
  return 1;
```

literally the last rva in that function is luaD_call, so the offset is 0x241D300
