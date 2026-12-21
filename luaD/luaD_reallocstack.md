# luaD_reallocstack

string `cannot resume non-suspended coroutine` first xref decompile

```c
  {
    v3 = "cannot resume non-suspended coroutine";
LABEL_9:
    sub_343BAA5(a1, a2: v3);
    return 2;
  }
  if ( a2 != 0 )

```
go to rva that is under the string and over return 2, double click

```c
    v10 = *(_DWORD *)(a1 + 40);
    v11 = v10 + 1;
    if ( v10 > 0 )
      v11 = 2 * v10;
    sub_246B2AF(a1, a2: v11, a3: 0);
    v9 = *(_QWORD *)(a1 + 96);
  }
  result = v9 + 16;
  *(_QWORD *)(a1 + 96) = result;
  return result;
```

in that function the last rva is the luaD_reallocstack, so offset is 0x246B2AF
