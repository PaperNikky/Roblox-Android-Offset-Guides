# ShapeCast

find string `Attempt to shapecast with distance %f. The maximum distance is %f`, first xref will be it 

```asm
.rodata:00000000003F5425 aAttemptToShape_1 db 'Attempt to shapecast with distance %f. The maximum distance is %f'
.rodata:00000000003F5425                                         ; DATA XREF: sub_5C46D28+F64↓o
```

that sub_ is the offset

# SphereCast

string `Attempt to spherecast with radius %f. The maximum radius is %f`, first xref, yup

```asm
.rdata:00000000076D6580 aAttemptToSpher db 'Attempt to spherecast with radius %f. The maximum radius is %f.',0
.rdata:00000000076D6580                                         ; DATA XREF: sub_A80DB0+9A9↑o
```

same logic as shapecast, sub_ is the offset

# BlockCast

string `Attempt to blockcast with side length %f. The maximum side length is %f` first xref

```asm
.rodata:00000000003D7B84 aAttemptToBlock db 'Attempt to blockcast with side length %f. The maximum side length'
.rodata:00000000003D7B84                                         ; DATA XREF: sub_5C458EC+EB↓o
```

first xref and first sub is the offset

# FastClusterEntity VTableRva

shift f4 search for ``typeinfo for'RBX::Graphics::FastClusterEntity``

```asmn
.data.rel.ro:0000000006EA1A28 `vtable for'RBX::Graphics::FastClusterEntity dq 0 ; offset to this
.data.rel.ro:0000000006EA1A30                 dq offset `typeinfo for'RBX::Graphics::FastClusterEntity
.data.rel.ro:0000000006EA1A38 off_6EA1A38     dq offset sub_5146840   ; DATA XREF: sub_5146302+DA↑o
.data.rel.ro:0000000006EA1A38                                         ; sub_5146840+1E↑o
```

that off_ should be the offset
