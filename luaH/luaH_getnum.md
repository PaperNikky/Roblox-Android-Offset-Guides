# luaH_getnum

string `too many results to unpack` first xref decompile

```c
          sub_23FF928(a1, a2: 1);
          ++v2;
        }
        while ( v11 != v2 );
      }
      sub_23FF928(a1, a2: 1);
      return v16;
    }
  }
  return result;
```

double click the last rva in that function

then in that functionm scroll to the end
```c
    v20 = &unk_78C820;
    if ( 16 * (unsigned __int64)(unsigned int)a2 + a1[11] - 16 < (unsigned __int64)v19 )
      v20 = (_QWORD *)(16LL * (unsigned int)a2 + a1[11] - 16);
  }
  *v19 = *(_OWORD *)sub_231397B(a1: *v20, a2: a3);
  v21 = a1[12];
  a1[12] = v21 + 16;
  return *(unsigned int *)(v21 + 12);
```

last rva in that function is the luaH_getnum
