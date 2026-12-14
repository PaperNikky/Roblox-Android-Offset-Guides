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

```

## Ill finish later

