# luaH_getstr

string `isdst` second xref decompile

```c
  sub_2407D83(a1, a2: 0xFFFFFFFFLL, a3: "isdst");
```

double click the sub that has that string as third arg

scroll to the very end, last rva is the luaH_getstr

```c
  v22 = strlen(s: a3);
  v23 = sub_230A860(a1, a2: a3, a3: v22);
  *(_OWORD *)*(_QWORD *)(a1 + 96) = *(_OWORD *)sub_2312826(a1: *v21, a2: v23);
  v24 = *(_QWORD *)(a1 + 96);
  *(_QWORD *)(a1 + 96) = v24 + 16;
  return *(unsigned int *)(v24 + 12);
```

so the offset is 0x2312826
