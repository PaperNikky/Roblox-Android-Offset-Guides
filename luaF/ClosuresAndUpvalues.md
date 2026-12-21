# luaF_close/luaF_findupval/luaF_newLclosure

press shift f4 and search for `vtable for'Luau::CodeGen::UnwindBuilderDwarf2`, double click that

```asm
.data.rel.ro:0000000006DD6A08 `vtable for'Luau::CodeGen::UnwindBuilderDwarf2 dq 0 ; offset to this
.data.rel.ro:0000000006DD6A10                 dq offset `typeinfo for'Luau::CodeGen::UnwindBuilderDwarf2
.data.rel.ro:0000000006DD6A18 off_6DD6A18     dq offset sub_4677444   ; DATA XREF: sub_2304BBA+99↑o
.data.rel.ro:0000000006DD6A18                                         ; sub_4677444+7↑o ...
```

first xref double click and decompile

```c
  *(_QWORD *)v7 = off_6DD6A18;
  *(_OWORD *)(v7 + 8) = 0;
  *(_OWORD *)(v7 + 24) = 0;
  *(_QWORD *)(v7 + 1064) = v7 + 40;
  *(_QWORD *)(v7 + 1072) = 0;
  *(_QWORD *)(a1 + 136) = v7;
  *(_QWORD *)(a1 + 8) = v7;
  *(_QWORD *)(a1 + 16) = sub_2306484;
  *(_QWORD *)(a1 + 24) = sub_4625058;
  return sub_2304CED(a1: a1 + 200);
```

last return sub_ double click, there you'll find table of functions, 

```c
  a1[26] = sub_246B20A; // luaF_close
  a1[27] = sub_24037A6; // luaF_findupval
  a1[28] = sub_23FDE4B; // luaF_newLclosure
```

those are luaF's

26 - luaF_close

27 - luaF_findupval

28 - luaF_newLclosure
