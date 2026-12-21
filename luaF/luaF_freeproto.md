# luaF_freeproto

string `compilation is unsupported on client builds` first xref decompile

last rva in that function, double click

```c
  sub_1B1ECEC(a1: v7, a2: "compilation is unsupported on client builds");
  v8 = 1;
  sub_2C578F0(a1: &v5, a2: v7);
  if ( v8 != 0 && (v7[0] & 1) != 0 )
    sub_1B1AD9E(a1: v7[2]);
  if ( v2 != 0 )
  {
    v3 = *(_QWORD *)(*(_QWORD *)(v2 + 72) + 112LL);
    sub_246B20A(a1: v3, a2: *(_QWORD *)(v3 + 80));
    sub_344CF2B(a1: v3);
```
that sub_344CF2B is the last rva, double click

```c
 v2 = *(_QWORD *)(a1 + 72);
  sub_246B20A(a1, a2: *(_QWORD *)(a1 + 80));
  sub_3434C04(a1, a2: a1, a3: sub_3436162);
  sub_230A725(a1, a2: *(_QWORD *)(*(_QWORD *)(a1 + 72) + 88LL), a3: 8LL * *(int *)(*(_QWORD *)(a1 + 72) + 72LL), a4: 0);
```

there's only one rva which is an arg of some function, double click that arg rva

```c
char __fastcall sub_3436162(__int64 a1, __int64 a2, __int64 a3)
{
  sub_23FF2E9(a1, a2: a3, a3: a2);
  return 1;
}
```

double click that only rva in the function

scroll to the very end

```c
    case 0xD:
      return result;
    case 0xE:
      return (char *)sub_246B09D(a1, a2, a3);
    case 0xF:
      return (char *)sub_23FF464(a1, a2, a3: 40, a4: *(unsigned __int8 *)(a2 + 2), a5: a3);
    default:
      return (char *)((unsigned int)*(unsigned __int8 *)(a2 + 1) - 4);
  }
```

case 0xE is luaF_freeproto
