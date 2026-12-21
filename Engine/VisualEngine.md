Made by goodknigh1 (1067852356953329795), thanks a lot for contributing to community!

# VisualEnginePointer

string `AutoCapture_{}_Frames-{}-{}.raw`, and go to the first xref Then f5 to decompile an it should look like this

```c
      byte_77F4BC0 = 1; // <-- right there
      v35 = v0;
      clock_gettime(clock_id: 1, &tp);
      tv_sec = tp.tv_sec;
      v29 = tp.tv_nsec;
      v33 = qword_72501E8;
      v6 = (unsigned int)dword_7719A90;
      v7 = strlen(s: "AutoCapture_{}_Frames-{}-{}.raw");
```

You wanna look for the first byte above the string

now take that byte's rva (77F4BC0 in this example) and you add 18 (hexadecimal) and there is your VisualEnginePointer (0x77F4BD8 in this example
