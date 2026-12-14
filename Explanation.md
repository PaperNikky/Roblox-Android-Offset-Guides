So, because IDA pro might be confusing for new people, and my writing style doesn't really account for beginners, this will explain what I mean by most abbreviations, keybinds and more stuff.

# KEYBINDS (IDA defaults)

Keybinds are a big thing in IDA, because, well, let's be honest, without them you aren't doing shit.

Whenever I say "decompile" or sometimes "open function", the keybind I mean is ***F5***. That opens pseudo C code view, showing the decompiled code of the specific function.

Whenever I say "string" or "search for string" I mean keybind ***SHIFT + F12***, which opens a list of most strings in the binary, then for "search" part, you have to press ***CTRL + F***, that will let you type and search for strings you need.

Keybind ***X:*** opens xrefs (cross references) to a function, cross references are where function is being used in other functions, sounds confusing but will make sense whenever you use that. On a specific function xref, sometimes ***CTRL + X*** is required instead of just ***X***, if ***X*** doesn't work, try ***CTRL + X***

Keybind ***SHIFT + F4:*** isn't used often in the guides, but it does let you get some great offsets. That keybind opens the names window, which I mainly use for RTTI searches, ***CTRL + F*** lets you type and search for names that you need.

# ABBREVIATIONS

Args - Arguments, those are values passed to the function

Sub_ - IDA's autogenned name for a function without a name

RVA - Relative Virtual Address, relative to an image base

RTTI - Run Time Type Information, contains information about types/classes at runtime

Hex - hexadecimal, 0x is prefix indicating that number is HEX. base 16 number system 0-9 and A = 10, B = 11, C = 12, D = 13, E = 14, F = 15, For example 0xFF is 255, multiply first F by 16, which would be 15*16, and then to result add second F, 240+15

Dec - Decimal, normal base 10 system, 0-9

Byte, word, dword, qword - 1, 2, 4 and 8 bytes and unk_ stands for unknown

Ptr - pointer

Pseudocode - decompiled human readable machine code

a1, a2... - automatically generated arguments for a function

v1, v2... - automatically generated variables

# MEMORY REGIONS

.text - Region in memory which contains actual machine instructions, that means all the functions are located there

.data - Region where executable stores global and static variables, can be modified runtime

.rdata - Read Only Data, region in memory which is read-only, contains all strings in the binary, cannot be modified runtime

.pdata - Procedure Data, contains `RUNTIME_FUNCTION` which IDA uses to find where function starts/ends, cannot be modified runtime
