# luaD_throw

string `stack overflow`, any xref

```c
    sub_27FF140(a1, a2: (unsigned int)"stack overflow", a3: v5, a4: v6, a5: v7, a6: v8);
    sub_3432E59(a1);
  ```

  rva after the string, double click

  ```c
  void __fastcall __noreturn sub_3432E59(__int64 a1)
{
  sub_27FF1D8(a1, a2: 2);
}
```

the only rva in that function is luaD_throw
