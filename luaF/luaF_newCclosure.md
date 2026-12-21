# luaF_newCclosure

string `luaR_constructobject` first xref decompile

```c
  *(_QWORD *)(a2 + 72) = sub_230A359(a1, a2: 0, a3: 1);
  v6 = (_QWORD *)sub_230BF83(a1, a2: 0, a3);
  v6[3] = sub_3449A72;
  v6[5] = sub_230A860(a1, a2: "luaR_constructobject", a3: 20);
  v6[4] = 0;
  v7 = sub_230D87A(a1, a2: *(_QWORD *)(a2 + 72), a3: *(_QWORD *)(*(_QWORD *)(a1 + 72) + 952LL));
```

v6 holds returned closure pointer of luaF_newCclosure, so v6 = sub_ is the function you need, also has zero as second arg
