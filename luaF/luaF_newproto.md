# luaF_newproto

string `=config` first xref decompile

```c
  if ( (unsigned int)sub_23FC8A8(a1: v9, a2: "=config", a3: v10, a4: v11, a5: 0) != 0 )
```

go to the sub that has that string

look for not enough memory in there, and above that theres sub that has another sub as second arg, double click the second arg

```c
  if ( (unsigned int)sub_230A1EC(a1, a2: sub_3436C02, a3: v15) == 4 )
  {
    v11 = 1;
    sub_230B823(a1, a2: "not enough memory", a3: 17);
  }
```

scroll to the very end, then scroll up until you see LODWORD = 0

```c
        {
          LODWORD(v30) = 0;
          v32 = 0;
          do
          {
            v33 = *(_BYTE *)(v4 + v31);
            v28 = (unsigned __int8)(v33 & 0x7F) << v30;
            ++v31;
            v32 |= v28;
            v30 = (unsigned int)(v30 + 7);
          }
          while ( v33 < 0 );
          v65 = v31;
        }
        v34 = sub_23FD9ED(a1: v27, a2: v29, a3: v28, a4: v30);
        *(_QWORD *)(v34 + 8) = v49;
        *(_DWORD *)(v34 + 156) = v58;
        v35 = *(_QWORD *)(v27 + 72);
        v36 = *(_DWORD *)(v35 + 21896);
```

so look for LODWORD, from there look down for while statement, and then under that there will be the luaF_newproto which in my case is sub_23FD9ED
