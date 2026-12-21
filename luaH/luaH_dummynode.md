# luaH_dummynode 

inside of luaH_clear there are two references to the same unk, that's the dummynode, so you'll need luaH_clear for this, im lazy to find other way, 

```c
  }
  if ( *(int *)(a1 + 12) <= 0 )
    *(_DWORD *)(a1 + 12) = 0;
  result = (__int64)&unk_78D1C8;
  if ( *(_UNKNOWN **)(a1 + 24) != &unk_78D1C8 )
  {
    v13 = *(_BYTE *)(a1 + 7);
    v14 = 1 << v13;
    result = 1;
    *(_DWORD *)(a1 + 12) = 1 << v13;
    if ( v13 != 31 )
    {
      if ( v14 >= 2 )
        result = (unsigned int)v14;
      result *= 32;
      v15 = 0;
      do
      {
        v16 = *(_QWORD *)(a1 + 24);
        *(_DWORD *)(v16 + v15 + 12) = 0;
        *(_DWORD *)(v16 + v15 + 28) = 0;
        v15 += 32;
      }
      while ( result != v15 );
    }
  }
  *(_BYTE *)(a1 + 6) = -1;
  return result;
```

so the offset is 0x78D1C8
