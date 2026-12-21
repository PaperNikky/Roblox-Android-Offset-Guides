# luaM_visitgco

string `[fixed string]` first xref decompile

```c
    a4: "[fixed string]");
  v21 = *(_QWORD *)(v7 + 112);
  v22 = sub_230A860(a1, a2: "error in error handling", a3: 23);
  v27(
    a1: v25,
    a2: v21 + 16 * (unsigned int)(*(_BYTE *)(v21 + 1) == 8),
    a3: v22 + 16 * (unsigned int)(*(_BYTE *)(v22 + 1) == 8),
    a4: "[fixed string]");
  sub_3434C04(a1, a2: &v24, a3: sub_344D3B2);
  return _stack_chk_guard;
```
at the very end theres return _stack_chk..., sub right above it, that is luaM_visitgco
