# ClientSend
string `Trying to send on a not ready channel!`, first xref
```asm
.rodata:0000000000519C00 aTryingToSendOn db 'Trying to send on a not ready channel!',0
.rodata:0000000000519C00                                         ; DATA XREF: sub_54247C8:loc_54249D2↓o ; // <-- this one
.rodata:0000000000519C00                                         ; sub_5424A1E:loc_5424C9A↓o
```

so the offset is 0x54247C8

# ClientChannelConfig
string `Failed to open send channel {}!`, first xref

```asm
.rodata:0000000000519C27 aFailedToOpenSe db 'Failed to open send channel {}!',0
.rodata:0000000000519C27                                         ; DATA XREF: sub_5424FA4+1B7↓o
```

so the offset is 0x5424FA4

# ClientVTable and ClientRTTI
jump to `RBX::NetworkBase::RbxTransportConnection`, should be vtable and after that a typeinfo

```asm
.data.rel.ro:0000000006EB15A8 `vtable for'RBX::NetworkBase::RbxTransportConnection dq 0 ; offset to this
.data.rel.ro:0000000006EB15B0                 dq offset `typeinfo for'RBX::NetworkBase::RbxTransportConnection
.data.rel.ro:0000000006EB15B8 off_6EB15B8     dq offset sub_5425E18   ; DATA XREF: sub_5423F34+29↑o
```

so the offset for ClientVTable is 0x6EB15A8

## ClientRTTI
use the same string but look only for typeinfo name, right after it there will be a string: `N3RBX11NetworkBase22RbxTransportConnectionE`

```asm
.rodata:0000000000A695E3 `typeinfo name for'RBX::NetworkBase::RbxTransportConnection db 'N3RBX11NetworkBase22RbxTransportConnectionE',0
.rodata:0000000000A695E3                                         ; DATA XREF: .data.rel.ro:0000000006EB16B8↓o
```

so the offset for ClientRTTI is 0xA695E3

# AppVTable
jump to `RBX::RbxTransport::Impl::RtcAppConnection`, should be a vtable and after that a typeinfo

```asm
.data.rel.ro:0000000006C6DA98 `vtable for'RBX::RbxTransport::Impl::RtcAppConnection dq 0 ; offset to this
.data.rel.ro:0000000006C6DAA0                 dq offset `typeinfo for'RBX::RbxTransport::Impl::RtcAppConnection
```

so AppVTable is 0x6C6DA98

# AppSend
string `overflow_size`, first xref

```asm
.rodata:00000000004402D7 aOverflowSize   db 'overflow_size',0    ; DATA XREF: sub_33038B6+1CC↓o
```

AppSend is 0x33038B6

# AppReceive and AppReceiveMaxBytes
string `[DFLog::RbxTransportRnaExpConnection] {}. receivePop. Channel {}` first xref
```asm
.rodata:00000000003C9A9E aDflogRbxtransp_315 db '[DFLog::RbxTransportRnaExpConnection] {}. receivePop. Channel {} '
.rodata:00000000003C9A9E                                         ; DATA XREF: sub_3303E32+346↓o
```

so AppReceive is 0x3303E32

## AppReceiveMaxBytes
string `[DFLog::RbxTransportRnaExpConnection] {}. receivePopMaxBytes`, first xref
```asm
.rodata:000000000024DFE2 aDflogRbxtransp_318 db '[DFLog::RbxTransportRnaExpConnection] {}. receivePopMaxBytes. Cha'
.rodata:000000000024DFE2                                         ; DATA XREF: sub_3304748+212↓o
```

so AppReceiveMaxBytes is 0x3304748

# StreamCreate / StreamAppend / StreamDestroy
string `RtcAppConnection::close`, first xref
```asm
.rodata:0000000000565FFF aRtcappconnecti_2 db 'RtcAppConnection::close',0
.rodata:0000000000565FFF                                         ; DATA XREF: sub_33028AA:loc_33029C2↓o
```

decompile it
```c
      sub_32D597A(a1: v35, a2: &v27);
      if ( (v28 & 1) != 0 )
        sub_1B1AD9E(a1: v29);
      v10 = *(_QWORD *)(a1 + 104);
      v11 = *(unsigned __int8 *)(a1 + 16);
      LOBYTE(v30) = 0;
      LOBYTE(v31) = 0;
      (*(void (__fastcall **)(__int64 *, __int64, __int64, __int64, _BYTE *, __int64, __int64, __int64))(*(_QWORD *)v10 + 40LL))(
        a1: &v27,
        a2: v10,
        a3: v11,
        a4: 1668575852,
        a5: v35,
        a6: v9,
        a7: v30,
        a8: v31);
      v21 = v28;
      sub_324643A(a1: v36); // this is StreamDestroy
    }
    sub_2C40730(a1: v35, a2: "RtcAppConnection::close", a3: 1, a4: 0); // <-- we are here
    v12 = *(_QWORD *)(*(_QWORD *)(a1 + 104) + 52896LL);
```

StreamDestroy is the only function here which has only one arg, so it's 0x324643A

## StreamAppend / StreamDestroy
this one is a bit different bcuz roblox divided into two helpers (create + append and close). I don't think is possible to find it without a sig: `55 48 89 E5 41 57 41 56 41 54 53 48 83 EC ?? 49 89 F7 48 89 FB 4C 8B 25 ?? ?? ?? ?? 49 8B 04 24 48 89 45 D8 BE`

```c
__int64 __fastcall sub_32D597A(__int64 a1, unsigned int *a2)
{
  __int64 v4; // rcx
  unsigned __int64 v5; // rax
  unsigned int v6; // r15d
  char v8; // [rsp+3h] [rbp-2Dh] BYREF
  unsigned __int32 v9; // [rsp+4h] [rbp-2Ch] BYREF
  __int64 v10; // [rsp+8h] [rbp-28h]

  v10 = unk_71A0060;
  sub_324635C(a1, a2: 10, a3: 8); // <-- StreamCreate
  v8 = 1;
  sub_324653E(a1: a1 + 8, a2: &v8, a3: 1); // <-- StreamAppend
  sub_324653E(a1: a1 + 8, a2: (char *)&jpt_32D2839[3] + 2, a3: 1); // <-- StreamAppend
  v4 = a2[1];
  v5 = (unsigned __int64)*a2 << 32;
  if ( (_BYTE)off_71211A8 == 0 )
    JUMPOUT(0x32D5A92);
  v6 = a2[1];
  v9 = __builtin_bswap32((v4 | v5) >> 32);
  sub_324653E(a1: a1 + 8, a2: &v9, a3: 4); // <-- StreamAppend
  v9 = __builtin_bswap32(v6);
  sub_324653E(a1: a1 + 8, a2: &v9, a3: 4); // <-- StreamAppend
  if ( unk_71A0060 != v10 )
    __stack_chk_fail();
  return a1;
}
```

StreamCreate is 0x324635C and StreamAppend is 0x324653E

# FailureFallbackToRbxTransport
string `failureFallbackToRbxTransport`, first xref

```asm
.rodata:000000000043437D aFailurefallbac db 'failureFallbackToRbxTransport',0
.rodata:000000000043437D                                         ; DATA XREF: sub_61BCAA4+1882↓o
```
so failureFallbackToRbxTransport is 0x61BCAA4

# RBXTransportDecrypt / RBXTransportEncrypt
## Decrypt
string `QuicServerSocket invalid retry token from {}`, first xref

```asm
.rodata:00000000003722A6 aDflogRbxtransp_117 db '[DFLog::RbxTransportQuicServerSocket] QuicServerSocket invalid re'
.rodata:00000000003722A6                                         ; DATA XREF: sub_327CA58+177E↓o
```
so it's 0x327CA58

## Encrypt
string `ngtcp2_crypto_generate_retry_token failed: {}`, first xref

```asm
.rodata:000000000056594D aNgtcp2CryptoGe db 'ngtcp2_crypto_generate_retry_token failed: {}',0
.rodata:000000000056594D                                         ; DATA XREF: sub_327C570+213↓o
```

so it's 0x327C570
