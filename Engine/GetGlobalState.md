# GetGlobalState

string `FrameRateManager`, 7th xref, decompile, go to the veryyyyy end

```c
        v35 = (float)(((unsigned __int64)v34 >> 1) | v34 & 1) + (float)(((unsigned __int64)v34 >> 1) | v34 & 1);
      else
        v35 = (float)v34;
      *(float *)(a1 + 84) = v35 * 0.0000009536743f;
    }
    v36 = sub_451C924(a1: v44, a2: 0);
    if ( v36 != 0 )
      *(_DWORD *)(a1 + 96) = sub_458AD6E(a1: v36);
  }
  if ( byte_713DE78 != 0 && unk_7166FC8 != 0 && byte_7123D80 != 0 )
  {
    v37 = *(_QWORD *)(a2 + 264);
    if ( v37 != 0
      && ((*(__int64 (__fastcall **)(__int64))(*(_QWORD *)v37 + 64LL))(a1: v37) & 0x2000000000000LL) != 0
      && *(_DWORD *)(a2 + 252) == 1
      && *(_BYTE *)(a1 + 92) == 0 )
    {
      v38 = sub_54261A4(a1: *(_QWORD *)(qword_7301980 + 24));
      v40 = v39;
      v41 = *(_DWORD *)(*(_QWORD *)(a2 + 264) + 2136LL) == 1;
      v42 = sub_1BE0582();
      sub_54280D6(
        a1: v40,
        a2: (unsigned int)(v41 + 1),
        a3: 0,
        a4: (__int64)(v42 * 1000.0) | ((__int64)(v42 * 1000.0) >> 63) & (__int64)(v42 * 1000.0 - 9.223372036854776e18));
      *(_QWORD *)(a1 + 56) = v38;
    }
  }
  return _stack_chk_guard;
  ```

  basically look for 0.0000009536743f, and second rva after it

  ```c
        *(float *)(a1 + 84) = v35 * 0.0000009536743f;
    }
    v36 = sub_451C924(a1: v44, a2: 0);
    if ( v36 != 0 )
      *(_DWORD *)(a1 + 96) = sub_458AD6E(a1: v36);
```

second rva that has (a1: v36) (it'll have different v), double click it

in there the whole function contains two rvas which are the same, those rvas are the getglobalstate

```c
__int64 __fastcall sub_458AD6E(__int64 a1)
{
  __int64 v2; // rbx
  __int64 v3; // rax
  int v4; // ecx
  BOOL v5; // edx
  int v6; // esi
  BOOL v7; // edi
  int v8; // r8d
  BOOL v9; // r9d
  _DWORD v11[6]; // [rsp+8h] [rbp-48h] BYREF

  v11[0] = 2;
  memset(&v11[1], 0, 20);
  v2 = sub_458ACDC(a1, a2: v11);
  v11[0] = 3;
  memset(&v11[1], 0, 20);
  v3 = sub_458ACDC(a1, a2: v11);
  v4 = 1;
  v5 = true;
  if ( v2 != 0 )
  ```

  so getglobalstate is 0x458ACDC

  <details>

<summary><b>press to verify!</b></summary>

so, theres not much to verify, but i can explain what function does, v2 and v3 are variables that store getglobalstate return values then it checks if the returned values arent zero before doing a bitmask check

when decompiled looks like this

```c
unsigned __int64 __fastcall sub_458ACDC(__int64 a1, __int64 a2)
{
  __int64 v3; // r14
  char v4; // al
  _DWORD *v5; // rcx

  v3 = sub_23F9C24();
  v4 = sub_213E6E0(a1: a2);
  v5 = (_DWORD *)(v3 + 760LL * ((v4 & 8) != 0) + 776);
  return (unsigned int)(*v5 - (_DWORD)v5)
       | ((unsigned __int64)(unsigned int)(*(_DWORD *)(v3 + 760LL * ((v4 & 8) != 0) + 780) - (_DWORD)v5) << 32);
}
```
  </details>
