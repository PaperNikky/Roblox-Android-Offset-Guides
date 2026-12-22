# luau_execute

string `cannot resume dead coroutine` first xref decompile

```c
    if ( *(_BYTE *)(v7 + 3) != 0 && *(_QWORD *)(v7 + 32) == 0 )
      sub_24CBDCF(a1, a2: v2);
    else
      *(_QWORD *)(a1 + 32) = *(_QWORD *)v6;
    return sub_3537C37(a1, a2: 0);
  }
  return result;
```

last rva in that function, above return result, double click

```c
        v9 = *(_QWORD *)(result + 32);
        v10 = *(_DWORD *)(v9 - 4);
        v11 = ((unsigned int)v10 >> 4) & 0xFF0;
        *(_OWORD *)(v8 + v11 + 32) = *(_OWORD *)(v8 + v11 + 48);
        v12 = v10 >> 16;
        if ( *(_DWORD *)(v8 + v11 + 60) == 0 )
          v12 = 1;
        *(_QWORD *)(*(_QWORD *)(a1 + 48) + 32LL) = v9 + 4LL * v12;
      }
      sub_245BAE3(a1);
    }
  }
  return result;
```

and inside of that function ALSO last rva in that function, that is luau_execute, above return result
