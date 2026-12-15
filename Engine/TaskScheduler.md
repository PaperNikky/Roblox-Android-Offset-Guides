# TaskSchedulerPtr
string `Default job arbiter must always be valid`, first xref, decompile

```c
if ( BYTE8(xmmword_783C818) == 0 && (unsigned int)sub_2C38780(a1: (char *)&xmmword_783C818 + 8) != 0 )
  {
    v6 = sub_1B14F6A(a1: 520);
    sub_2062F9E(a1: v6);
    *(_QWORD *)&xmmword_783C818 = v6;
    sub_2C38890(a1: (char *)&xmmword_783C818 + 8);
  }
  v2 = xmmword_783C818;
  v3 = *(_QWORD *)(xmmword_783C818 + 504);
  if ( v3 == 0 )
    sub_6B43D99(a1: 0, a2: "kTypeOnSessionTransitions");
  *a1 = v3;
  v4 = *(_QWORD *)(v2 + 512);
  a1[1] = v4;
  if ( v4 != 0 )
    __sync_add_and_fetch((volatile signed __int64 *)(v4 + 8), 1);
  return a1;
}
```

see that first if?, that xmmmword_ or whatever it is for u is TaskSchedulerPtr, so TaskSchedulerPtr is 0x783C818

# TaskSchedulerJobStart
string `[FLog::TaskSchedulerRun] JobStart %s`, first xref

```asm
.rodata:000000000036C35C aFlogTaskschedu_2 db '[FLog::TaskSchedulerRun] JobStart %s',0
.rodata:000000000036C35C                                         ; DATA XREF: sub_20D9E42:loc_20D9EC6↓o
```

so TaskSchedulerJobStart is 0x20D9E42

# TaskSchedulerJobStop
string `[FLog::TaskSchedulerRun] JobStop %s`, first xref

```asm
.rodata:00000000004CCC8C aFlogTaskschedu_4 db '[FLog::TaskSchedulerRun] JobStop %s',0
.rodata:00000000004CCC8C                                         ; DATA XREF: sub_20DA0D0:loc_20DA1FB↓o
```

so TaskSchedulerJobStop is 0x20DA0D0

# TaskSchedulerJobConstructor
string `[FLog::TaskSchedulerInit] Job Created - this(%p) arbiter(%p)`, first xref

```asm
.rodata:00000000003FE461 aFlogTaskschedu db '[FLog::TaskSchedulerInit] Job Created - this(%p) arbiter(%p)',0
.rodata:00000000003FE461                                         ; DATA XREF: sub_20822DA+1B7↓o
```

so TaskSchedulerJobConstructor is 0x20822DA

# TaskSchedulerJobInit
string `Can't initialize the TaskScheduler before flags have been loaded`, first xref

```asm
.rodata:000000000038A01A aCanTInitialize db 'Can',27h,'t initialize the TaskScheduler before flags have been l'
.rodata:000000000038A01A                                         ; DATA XREF: sub_2062F9E:loc_206356F↓o
```

so TaskSchedulerJobInit is 0x2062F9E

# TaskSchedulerJobStep
string `nameAssigner`, first xref

```asm
.rodata:000000000034F451 aNameassigner   db 'nameAssigner',0     ; DATA XREF: .data.rel.ro:0000000006BC9AB8↓o
```

so TaskSchedulerJobInit is 0x6BC9AB8
