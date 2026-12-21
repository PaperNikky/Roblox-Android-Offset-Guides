# getLuauSecurityFlags

string `FrameRateManager`, 7th xref and go to the very end

```c
        v35 = (float)(((unsigned __int64)v34 >> 1) | v34 & 1) + (float)(((unsigned __int64)v34 >> 1) | v34 & 1);
      else
        v35 = (float)v34;
      *(float *)(a1 + 84) = v35 * 0.0000009536743f;
    }
    v36 = sub_451C924(a1: v44, a2: 0);
    if ( v36 != 0 )
      *(_DWORD *)(a1 + 96) = sub_458AD6E(a1: v36); // second rva after 0.0000009536743f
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

  second rva after 0.0000009536743f, double click that, i mean you dont have to double click, thats the getLuausecurityflags

  so the offset is 0x458AD6E

  
