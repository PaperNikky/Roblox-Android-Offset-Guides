# FireServer

string `FireServer can only be called from the client`, first xref will be it

```asm
.rodata:00000000004BE6E4 aFireserverCanO db 'FireServer can only be called from the client',0
.rodata:00000000004BE6E4                                         ; DATA XREF: sub_4E579AA+28C↓o
.rodata:00000000004BE6E4                                         ; sub_4E58598+28C↓o
```

# FireClient

string `FireClient can only be called from the server`, first xref

```asm
.rodata:00000000003F0006 aFireclientCanO db 'FireClient can only be called from the server',0
.rodata:00000000003F0006                                         ; DATA XREF: sub_4E57E56+23D↓o
.rodata:00000000003F0006                                         ; sub_4E588EA+23D↓o
```

# FireAllClients

string `FireAllClients can only be called from the server`, first xref

```asm
.rodata:000000000040D492 aFireallclients_0 db 'FireAllClients can only be called from the server',0
.rodata:000000000040D492                                         ; DATA XREF: sub_4E58320+1FB↓o
.rodata:000000000040D492                                         ; sub_4E58D26+1FB↓o
```

# FireProximityPrompt

string `ProximityPrompt_Triggered`, first xref

```asm
.rodata:000000000056F2A1 aProximitypromp_6 db 'ProximityPrompt_Triggered',0
.rodata:000000000056F2A1                                         ; DATA XREF: sub_4DA92B6+40D↓o
```

so the offset is 0x4DA92B6

# InvokeServer

string `InvokeServer can only be called from the client`, first xref

```asm
.rodata:0000000000297728 aInvokeserverCa db 'InvokeServer can only be called from the client',0
.rodata:0000000000297728                                         ; DATA XREF: sub_5A0DAC4+438↓o
```

# InvokeClient

string `InvokeClient can only be called from the server`, first xref

```
.rodata:0000000000380929 aInvokeclientCa db 'InvokeClient can only be called from the server',0
.rodata:0000000000380929                                         ; DATA XREF: sub_5A0E79C+35A↓o
```

to get the offset, just remove sub_ from the RVA, therefore InvokeClient will be 0x5A0E79C
