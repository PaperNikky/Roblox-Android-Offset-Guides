# ClientChannelConfig
string `Failed to open send channel {}!`, first xref

```c
LABEL_8:
    if ( byte_7167A00 == 0 )
    {
      sub_53F5ADA(a1: v5);
      sub_33E6DAF(a1: "Failed to open send channel {}!"); // <-- this one
    }
    v9 = *(_QWORD *)&dword_7167040;
    if ( (unsigned __int8)dword_7167040 >= 6u && BYTE1(dword_7167040) >= 3u )
    {
      v10 = off_7167048;
      v14[0] = sub_53F5ADA(a1: v5);
      *(_QWORD *)&v13 = 12;
      *((_QWORD *)&v13 + 1) = v14;
      sub_2014F25(
        a1: v9,
        a2: (__int64)v10,
        a3: 3u,
        a4: (__int64)"[DFLog::RbxTransportIntegration] Failed to open send channel {}!",
        a5: 64,
        a6: 1,
        a7: v13);
    }
  }
```
