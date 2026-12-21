# Luau Load

string `=config"` first xref decompile it

```c
    v11 = *((_QWORD *)a2 + 1);
  }
  if ( (unsigned int)sub_23FC8A8(a1: v9, a2: "=config", a3: v10, a4: v11, a5: 0) != 0 )
  {
    v12 = sub_240309F(a1: v9, a2: 0xFFFFFFFFLL, a3: 0);
    sub_1B1ECEC(a1, a2: v12);
```

the rva that has =config as its second arg IS the luau load

so the offset is 0x23FC8A8

when decompiled has not enough memory as the only string in the function
