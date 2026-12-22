# luau_clonefunction

string Unexpected type in script compilation cache., first xref decompile
```c
  if ( (unsigned int)sub_2276CFC(a1, a2: 0xFFFFFFFFLL) != 0 ) /*0x2355608*/
  {
    if ( (unsigned int)sub_2276CFC(a1, a2: 0xFFFFFFFFLL) != 7 ) /*0x235561c*/
    {
      sub_2276D68(a1, a2: 4294967293LL); /*0x23557c0*/
      sub_23F5AA8( /*0x23557cc*/
        format: "Unexpected type in script compilation cache.",
        a2: v31,
        a3: v32,
        a4: v33,
        a5: v34,
        a6: v35,
        a7: v36,
        a8: v37,
        a9: v38[0]);
    }
    sub_2358E4C(a1, a2, a3: 0xFFFFFFFFLL); /*0x235562c*/
    sub_23BE000(a1: a2, a2: -1); /*0x2355638*/  // <-- luau_clonefunction
    sub_2276F64(a1: a2, a2: 4294967294LL); /*0x2355644*/
    v18 = 0; /*0x2355648*/
    goto LABEL_10; /*0x235564c*/
  }
```

you'll be put here, the call to sub_23BE000 is luau_clonefunction

so the offset is 0x23BE000
