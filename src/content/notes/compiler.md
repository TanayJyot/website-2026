---
tags: 
aliases:
  - compilation
---
# compiler
##
- The extreme version of this is [[C]] which gives you a `.exe` file that is in machine code and can be run directly by the computer.
- The languages that are compiled directly make calls to the [[Operating System]], (unlike interpreted languages that have some sort of a layer on top)
- Because the C program that is run on a mac will only execute on the Mac.

___
## 
- `gcc-S helloworld.c` will allow you to see the assembly code for a file. 
- Assembler would then convert the assembly code into object code
- `as helloworld.s -o helloworld.o` to get the object code
- `gcc helloworld.s` to calls `helloworld.s` and then  `a.out`.
- executable is specific to Operating System and system configuration. 

### Linking stage
- If there are multiple files that are needed then they can be combined during the linking stage. 
	- ![[Pasted image 20250422202532.png]]
- You can do this also directly by
```bash
gcc -c compare_sorts.c
gcc -c sorts.c

...

gcc compare_sorts.o sort.o
```
- So you can create the files first in object form and then assemble them together. 
- We can use this to recreate a single file if there is a change instead of remaking all of them. 
- [[header file]]
- [[make file]]
