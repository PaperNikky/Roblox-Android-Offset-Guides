# hashlookup

string `data_model_service_init_part3_begin` first xref decompile

```c
sub_1FFB80A(a1: v129, a2: "data_model_service_init_part3_begin", a3: 35, a4: (__int64)(v133 * 1000.0) + v130);
  sub_22BA918(a1: v35);
  sub_22BB470(a1: v35);
  sub_22BBF9E(a1: v35);
  sub_22BC7F2(a1: v35);
  sub_22BCED4(a1: v35);
  sub_22BD904(a1: v35);
  v134 = sub_1B3A370(a1: "GamePassService");
  sub_214322E(a1: v373, a2: v35, a3: v134);
  v135 = v374;
  if ( v374 != nullptr && __sync_fetch_and_add(v374 + 1, 0xFFFFFFFFFFFFFFFFLL) == 0 )
  {
```

look for function  that has GamePassService as its first arg, that's the hashlookup
