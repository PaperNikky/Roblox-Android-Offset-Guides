# luaV_tostring.md

string `string length overflow` first xref decompile

```c
          while ( v18[3] == 5 || (unsigned int)sub_249CC49(a1: v15, a2: v18) != 0 )
          {
            v21 = *(unsigned int *)(*(_QWORD *)v18 + 20LL);
            if ( 0x40000000 - v20 < v21 )
              sub_27FF072(
                a1: v15,
                a2: "string length overflow",
```

sub_ right above the string, thats luaV_tostring

also is first sub in function itself

```c
  int v42; // [rsp+4Ch] [rbp-234h]
  char v43; // [rsp+50h] [rbp-230h] BYREF

  v14 = a3;
  v15 = a1;
  do
  {
    v39 = a2;
    v16 = *(_QWORD *)(v15 + 88);
    v17 = (_DWORD *)(v16 + 16LL * v14);
    v35 = 16LL * v14;
    v18 = v17 - 4;
    v19 = *(v17 - 1);
    if ( (v19 == 5 || v19 == 3) && (v17[3] == 5 || (unsigned int)sub_249CC49(a1: v15, a2: v16 + 16LL * v14) != 0) )
```

