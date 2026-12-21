# luaH_resizearray

string `destination wrap around` first xfef decompile

scroll to the end and just look at this magic

```c
      if ( v5 - 1 <= (int)v23 )
      {
        v24 = (unsigned int)(v18 + v5);
        if ( (int)v24 > (int)v23 )
        {
          HIDWORD(v26) = v22;
          sub_2470AA6( // <-- this!!!!!
            a1,
            a2: v21,
            a3: v24,
            a4: v23,
            a5: v8,
            a6: v9,
            a7: v10,
            a8: v11,
            a9: v12,
            a10: v13,
            a11: v14,
            a12: v15,
            a13: v16,
            a14: v17);
          LOBYTE(v22) = BYTE4(v26);
        }
      }
    }
    sub_24836D6(
      a1,
      a2: v7,
      a3: (unsigned int)v3,
      a4: (unsigned int)v4,
      a5: (unsigned int)v5,
      a6: (unsigned __int8)v22,
      a7: v26);
  }
  sub_230AEBD(a1, a2: v7);
  return 1;
```

that 14 arg function (ida shows 14, it actually takes three) is the luaH_resizearray
