# luaM_realloc_

take luaD_pcall offset which i have a [guide](https://github.com/PaperNikky/Roblox-Android-Offset-Guides/blob/main/luaD/luaD_pcall.md) on, decompile it and scroll to the bottom

```c
LABEL_18:
        v20 = *(_QWORD *)(a1 + 80) + a4;
        sub_246B20A(a1, a2: v20);
        sub_24AFE1E(a1, a2: v11, a3: v20);
        v21 = *(_QWORD *)(a1 + 112) + v8;
        *(_QWORD *)(a1 + 56) = v21;
        *(_QWORD *)(a1 + 88) = *(_QWORD *)(v21 + 24);
        sub_343B8AF(a1);
        return v14;
      }
    }
    else if ( v17 != v18 )
    {
      goto LABEL_18;
    }
    v19 = *(void (__fastcall **)(__int64, __int64, __int64))(*(_QWORD *)(a1 + 72) + 1640LL);
    if ( v19 == nullptr )
      goto LABEL_18;
    v19(a1, a2: v10, a3: v9);
    result = 0;
    if ( *(_BYTE *)(a1 + 3) != 6 )
      goto LABEL_18;
  }
  return result;
```

double click the last rva in the function, above return v__ and has 1 arg

```c
__int64 __fastcall sub_343B8AF(__int64 a1)
{
  __int64 result; // rax
  __int64 v3; // r14
  __int64 v4; // rax

  result = *(int *)(a1 + 44);
  if ( result >= 20001 )
  {
    v3 = *(_QWORD *)(a1 + 112);
    if ( (int)(-1431655765 * ((unsigned __int64)(*(_QWORD *)(a1 + 56) - v3) >> 4)) <= 19998 )
    {
      v4 = sub_246B400(
             a1,
             a2: *(_QWORD *)(a1 + 112),
             a3: 48 * result,
             a4: qword_EA600,
             a5: *(unsigned __int8 *)(a1 + 2));
      *(_QWORD *)(a1 + 112) = v4;
      *(_DWORD *)(a1 + 44) = 20000;
      *(_QWORD *)(a1 + 56) = v4 + *(_QWORD *)(a1 + 56) - v3;
      result = v4 + 959952;
      *(_QWORD *)(a1 + 104) = result;
    }
  }
  return result;
}
```

in there its only one sub for the whole function, thats the luaM_realloc_
