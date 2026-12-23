# luaL_argerrorL/luaL_addlstring/luaL_pushresult/luaL_prepbuffsize

string `invalid conversion specifier` first xref decompile that

```c
        goto LABEL_21;
      if ( __strchr_chk(a1: "aAbBcdHIjmMpSUwWxXyYzZ%", a2: (unsigned int)v4[1], a3: 24) == 0 )
        sub_354631E(a1, a2: 1, a3: "invalid conversion specifier"); // luaL_argerrorL
      format[1] = *++v4;
      v8 = strftime(s, maxsize: 0xC8u, format, tp: v6);
      sub_245E498(a1: &v16, a2: s, a3: v8); // luaL_addlstring
LABEL_24:
      ++v4;
    }
    if ( *v4 == 0 )
    {
      sub_245E4E6(a1: &v16);
      return 1;
    }
LABEL_21:
    v9 = v16;
    if ( v17 == (__int64 *)v16 )
    {
      sub_3546647(a1: &v16, a2: 1, a3: 0xFFFFFFFFLL); // luaL_prepbuffsize
      LOBYTE(v7) = *v4;
      v9 = v16;
```

sub that has the string in 3rd arg is the luaL_argerrorL

next sub after it is the luaL_addlstring (also it is under the strftime)

then in if statement above return 1 it is the luaL_pushresult

and the last one is above LOBYTE in if statement, that is luaL_prepbuffsize
