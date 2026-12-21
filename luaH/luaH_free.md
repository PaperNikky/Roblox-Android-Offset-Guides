# luaH_free

string `compilation is unsupported on client builds` first xref decompile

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
  }
  *(_QWORD *)(a1 + 16) = v6;
  *(_OWORD *)a1 = v5;
  *(_BYTE *)(a1 + 24) = 1;
  return a1;
```

last rva in that function, decompile

```c
__int64 __fastcall sub_344CF2B(__int64 a1)
{
  __int64 v2; // r14
  void (__fastcall *v3)(__int64); // rax

  v2 = *(_QWORD *)(a1 + 72);
  sub_246B20A(a1, a2: *(_QWORD *)(a1 + 80));
  sub_3434C04(a1, a2: a1, a3: sub_3436162);
  sub_230A725(a1, a2: *(_QWORD *)(*(_QWORD *)(a1 + 72) + 88LL), a3: 8LL * *(int *)(*(_QWORD *)(a1 + 72) + 72LL), a4: 0);
  sub_344CDB9(a1, a2: a1);
```

the only rva that is an arg of a function, decompile that

```c
char __fastcall sub_3436162(__int64 a1, __int64 a2, __int64 a3)
{
  sub_23FF2E9(a1, a2: a3, a3: a2);
  return 1;
}
```

double click that only rva

scroll down till case 6

```c
                       a5: a3);
    case 6:
      return (char *)sub_23FF566(a1, a2, a3); // <-- this is luaH_free
    case 7:
      return (char *)sub_23FF464(
                       a1,
                       a2,
                       a3: 16 * (unsigned int)*(unsigned __int8 *)(a2 + 6)
                     + (unsigned __int64)(16 * (unsigned int)(*(_BYTE *)(a2 + 3) != 0))
                     + 32,
                       a4: *(unsigned __int8 *)(a2 + 2),
                       a5: a3);
    case 8:
      return (char *)sub_27A3F8F(a1, a2, a3);
    case 9:
      return (char *)sub_27A40B1(a1, a2, a3);
    case 0xA:
      return (char *)sub_27ACF95(a1, a2, a3);
    case 0xB:
      return (char *)sub_344A08C(a1, a2, a3);
    case 0xC:
      return (char *)sub_344A108(a1, a2, a3);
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

so it is in case six, the offset is 0x23FF566
