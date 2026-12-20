# Require Bypass

string `Cannot require a non-RobloxScript module from a RobloxScript`, or `Cannot require a non-` because you dont need a full string, first xref decompile

```c
    if ( v25 != nullptr )
      __sync_add_and_fetch(v25 + 1, 1);
    if ( *(_BYTE *)(sub_240A988(a1: *(_QWORD *)(*(_QWORD *)(*(_QWORD *)(v93 + 16) + 24LL) + 40LL)) + 8) == 0 )
    {
      v27 = *(_QWORD *)(v93 + 16);
      v114 = *(__int128 **)(v27 + 80);
      v113 = *(_OWORD *)(v27 + 64);
      v28 = sub_213E6E0(a1: &v113);
      v33 = *(_QWORD *)(v24 + 0x120);
      if ( (v28 & 8) != 0 )
      {
        if ( (v33 & 1) == 0 )
        {
          v34 = "Cannot require a non-RobloxScript module from a RobloxScript";
```

under __sync_add_and_fetch that rva double click it

```c
__int64 __fastcall sub_240A988(__int64 a1)
{
  if ( *(int *)(a1 + 5344) >= 3 )
    sub_6B43D99(a1: 0, a2: &aComRobloxEngin_1[-442813]);
  return a1 + 0x9D0;
}
```

return a1 + value (0x9D0) is the require bypass, so the offset is 0x9D0
