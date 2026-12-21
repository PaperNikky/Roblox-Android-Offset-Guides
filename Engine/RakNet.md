this will be **VERY** repetitive, and long, use ctrl f to find specific offset if you're searching for one

# raknetrecieve

string `[DFLog::NetworkTrace] Incoming packet error: length <= 2 || buffe`, first xref it is

```asm
.rodata:00000000004D6B3B aDflogNetworktr_2 db '[DFLog::NetworkTrace] Incoming packet error: length <= 2 || buffe'
.rodata:00000000004D6B3B                                         ; DATA XREF: sub_437D54C+165↓o
```

yes that sub_ is the offset

# RaknetReportNetworkError

string `ConnectionFailure` first xref again!

```asm
.rodata:00000000003658D2 aConnectionfail_0 db 'ConnectionFailure',0
.rodata:00000000003658D2                                         ; DATA XREF: sub_61D1E74+1D6↓o
.rodata:00000000003658D2                                         ; sub_61D1E74+FA2↓o
```
first xref is the offset

# RaknetHandleConnectionState

string `updateServerConnectionState` first xref

```asm
.rodata:00000000004A941A aDflogNetworktr_17 db '[DFLog::NetworkTrace] updateServerConnectionState::: sc(%s).old_s'
.rodata:00000000004A941A                                         ; DATA XREF: sub_61D3CA4+101↓o
```

same good old first xref

# RakNetReliabilityLayerSend

string `[FLog::Network] out of memory in raknet at callsite %ld`, second xref decompile

```asm
char (**__fastcall sub_4366765(__int64 a1, int a2, __int64 a3, __int64 a4, int a5, int a6, char a7))[20]
{
  char (**result)[20]; // rax

  result = &off_713E4A0;
  if ( (unsigned __int8)off_713E4A0 >= 6u && BYTE1(off_713E4A0) >= 3u )
    return (char (**)[20])sub_2135DD5(
                            a1: (_DWORD)off_713E4A0,
                            a2: (_DWORD)off_713E4A8,
                            a3: (unsigned int)"[FLog::Network] out of memory in raknet at callsite %ld",
                            a4: a2,
                            a5,
                            a6,
                            a7);
  return result;
}
```

press x on sub_4366765 (sub of the function) and first xref will be it

Down	p	sub_4380BF6+84A	call    sub_4366765

# RakNetSendBuffered

string `[FLog::Network] out of memory in raknet at callsite %l` first xref is it

```asm
.rodata:000000000033B22B aFlogNetworkOut db '[FLog::Network] out of memory in raknet at callsite %ld',0
.rodata:000000000033B22B                                         ; DATA XREF: sub_435E6AA+2DF↓o
.rodata:000000000033B22B                                         ; sub_4366765+29↓o ...
```

# RakPeerProcessNetworkPacket

`DDoSPktDropped` first xref

```asm
.rodata:00000000002C72A8 aDdospktdropped db 'DDoSPktDropped',0   ; DATA XREF: sub_4371142:loc_4371286↓o
.rodata:00000000002C72A8                                         ; sub_4371142+30B↓o
```

# UpdateNetworkLoop

stringy `[FLog::Network] Timed-out: Failed to gracefully end update loop w`

```asm
.rodata:000000000054CAFC aFlogNetworkTim db '[FLog::Network] Timed-out: Failed to gracefully end update loop w'
.rodata:000000000054CAFC                                         ; DATA XREF: sub_435D340+FB↓o
```

# SendPacketsToSelf

string `[FLog::Network] RakPeer::SendPacketsToSelfToUnblockSocketReceiveT` first xref

```asm
.rodata:000000000054CA4A aFlogNetworkRak_3 db '[FLog::Network] RakPeer::SendPacketsToSelfToUnblockSocketReceiveT'
.rodata:000000000054CA4A                                         ; DATA XREF: sub_435D340+4FB↓o
```

# RakPeerReceive

string `[DFLog::RaknetJoinOrDisconnectRequest] RakNet Receiving %s packet` first xref

```asm
.rodata:00000000004B9BE4 aDflogRaknetjoi db '[DFLog::RaknetJoinOrDisconnectRequest] RakNet Receiving %s packet'
.rodata:00000000004B9BE4                                         ; DATA XREF: sub_435F1A0+EF↓o
```

# RakPeerVirtualTable

shift f4 search for ``vtable for'RakNet::RakPeer`` you can copy directly from that menu so it'll be
`vtable for'RakNet::RakPeer	0000000006DAFD28	

0x6DAFD28 is the offset

# convertItemEnumToString

string `Item type unknown` first xref, decompile

```asm
.rodata:0000000000383C6A aItemTypeUnknow db 'Item type unknown',0
.rodata:0000000000383C6A                                         ; DATA XREF: sub_6231292:loc_62312A8↓o
```

```c
const char *__fastcall sub_6231292(unsigned int a1)
{
  if ( a1 > 0x2C )
    return "Item type unknown";
  else
    return (char *)dword_B34EA0 + dword_B34EA0[a1];
}
```

go to xrefs of function itself (press x on sub_ of the function) and first xref will be the convertitemenumtostring

Down	j	sub_62312B0+2F2	jmp     sub_6231292

# RakNetEncrypt

string `encryptionResult` first xref but do NOT decompile

```asm
.text:0000000004384262 ; ---------------------------------------------------------------------------
.text:0000000004384262
.text:0000000004384262 loc_4384262:                            ; CODE XREF: sub_4383D8E+48F↑j
.text:0000000004384262                 mov     r14, [rbp+var_318]
.text:0000000004384269
.text:0000000004384269 loc_4384269:                            ; CODE XREF: sub_4383D8E+4D2↑j
.text:0000000004384269                 mov     rsi, [rbp+var_338]
.text:0000000004384270                 add     rsi, r13
.text:0000000004384273                 mov     edx, r15d
.text:0000000004384276                 sub     edx, r13d
.text:0000000004384279                 mov     rdi, [r14]
.text:000000000438427C                 call    sub_438DDC6
.text:0000000004384281                 mov     dword ptr [rbp+var_320], eax
.text:0000000004384287                 test    eax, eax
.text:0000000004384289                 mov     r13, r14
.text:000000000438428C                 jz      loc_4384591
.text:0000000004384292                 movdqu  xmm0, xmmword ptr [r13+118h]
.text:000000000438429B                 pcmpeqd xmm1, xmm1
.text:000000000438429F                 psubq   xmm0, xmm1
.text:00000000043842A3                 movdqu  xmmword ptr [r13+118h], xmm0
.text:00000000043842AC                 lea     rsi, off_6DB13D0 ; "RakNetEncryptionResultCounter"
.text:00000000043842B3                 lea     rdi, [rbp+var_2C0]
.text:00000000043842BA                 call    sub_4316F3C
.text:00000000043842BF                 lea     r15, [rbp+var_268]
.text:00000000043842C6                 mov     rdi, r15
.text:00000000043842C9                 call    sub_2099FD6
.text:00000000043842CE                 mov     rdi, r15
.text:00000000043842D1                 call    sub_20CAC9C
.text:00000000043842D6                 mov     r12d, dword ptr [rbp+var_320]
.text:00000000043842DD                 lea     rsi, aEncryptionresu ; "encryptionResult"
```

scroll up until you see line of ------, second loc_ will be the RakNetEncrypt, so in this case it is 0x4384269
