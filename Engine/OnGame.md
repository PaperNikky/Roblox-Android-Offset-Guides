# OnGameLoaded
string `onGameLoaded() SessionReporterState_GameLoaded placeId:%lld`, first xref

```asm
.rodata:000000000038C51A aOngameloadedSe db 'onGameLoaded() SessionReporterState_GameLoaded placeId:%lld',0
.rodata:000000000038C51A                                         ; DATA XREF: sub_24CF286+61↓o
```

so OnGameLoaded is 0x24CF286

# OnGameLeave
string `onGameLeaveBegin() SessionReporterState_GameExitRequested placeId:%lld`, first xref
```asm
.rodata:000000000033371C aOngameleavebeg db 'onGameLeaveBegin() SessionReporterState_GameExitRequested placeId'
.rodata:000000000033371C                                         ; DATA XREF: sub_2CAA308+F↓o
.rodata:000000000033371C                                         ; sub_2CAF9FC+B6↓o ...
```
so OnGameLeave is 0x2CAA308
