# Assembly

NOP => does not change anything in the registers
## CPU Registers

| 64-bit | 32-bit | 16-bit | 8-bit High | 8-bit Low |
| :----: | :----: | :----: | :--------: | :-------: |
|  rax   |  eax   |   ax   |     ah     |    al     |
|  rcx   |  ecx   |   cx   |     ch     |    cl     |
|  rdx   |  edx   |   dx   |     dh     |    dl     |
|  rbx   |  ebx   |   bx   |     bh     |    bl     |
|  rsp   |  esp   |   sp   |            |    spl    |
|  rbp   |  ebp   |   bp   |            |    bpl    |
|  rsi   |  esi   |   si   |            |    sil    |
|  rdi   |  edi   |   di   |            |    dil    |
|   r8   |  r8d   |  r8w   |            |    r8b    |
|   r9   |  r9d   |  r9w   |            |    r9b    |
|  r10   |  r10d  |  r10w  |            |   r10b    |
|  r11   |  r11d  |  r11w  |            |   r11b    |
|  r12   |  r12d  |  r12w  |            |   r12b    |
|  r13   |  r13d  |  r13w  |            |   r13b    |
|  r14   |  r14d  |  r14w  |            |   r14b    |
|  r15   |  r15d  |  r15w  |            |   r15b    |
### Special CPU register usage

**64 bit systems**

| Register | Usage                                             |
| -------- | ------------------------------------------------- |
| RIP      | holds address of the next instruction to execute. |
| RSP      | always points towards top of the stack.           |
| RBP      | used as a frame pointer for function stack frame. |
| RAX      | used for function return value                    |

**32 bit systems**

| Register | Usage                                             |
| -------- | ------------------------------------------------- |
| EIP      | holds address of the next instruction to execute. |
| ESP      | always points towards top of the stack.           |
| EBP      | used as a frame pointer for function stack frame. |
| EAX      | used for function return value                    |



## Starting Template
```assembly
.global _start
.intel_syntax noprefix 

_start:
```


## Assembly Instructions

| Keyword | Define                                                                                                                                                                                            |
| ------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Mov     | Copies a value from one register or memory location to another.                                                                                                                                   |
| lea     | Calculates an address or arithmetic expression and stores the result; it doesn’t read the memory at that address.                                                                                 |
| push    | Places a value on the stack; on x86-64, `rsp` usually decreases by 8 bytes.                                                                                                                       |
| pop     | Takes a value from the top of the stack and puts it in a register or memory; `rsp` usually increases by 8 bytes.                                                                                  |
| add     | Adds two values and stores the result.                                                                                                                                                            |
| sub     | Subtracts one value from another and stores the result.                                                                                                                                           |
| inc/dec | Increments or decrements a value by 1.                                                                                                                                                            |
| cmp     | Compares two values by setting CPU flags; it doesn’t store the subtraction result.                                                                                                                |
| test    | Performs a bitwise AND to set flags, without storing the result.                                                                                                                                  |
| jmp     | Jumps unconditionally to another instruction.                                                                                                                                                     |
| je/jz   | "jump if equal" - jumps when the zero flag is set, typically after `cmp` finds equal values.<br><br>"jump if zero" - jumps when the zero flag is set, typically after an operation produces zero. |
| jne/jnz | "jump if not equal" - jumps when no zero flag is set<br><br>"jump if not zero" - jumps when no zero flag is set, normally after operation produces zero.                                          |
| call    | calls a function, saving return address in stack                                                                                                                                                  |
| ret     | Returns from a function using the saved return address.                                                                                                                                           |
| syscall | Requests a service from operating system - kernel                                                                                                                                                 |


## Stack 

## Stack Contents

## Stack Frame 
Generated section of stack when a function is called. Contains all data needed to run a function

## Stack Operations
PUSH and POP are instructions used to interact with the stack. The stack is a Last-In-First-Out (LIFO) data structure, and these instructions are fundamental for saving and restoring data.



CF => Carry Flag ( turns on when, a carry over is needed )

ZF => Zero Flag (  )

OF => Overflow flag ( Indicates signed overflow )
Positive dekhi negative ko range mah jada, ra negative dekhi positive range samma gayo bhani OF flag on huncha.

Sign Flag (SF) (bit 7)
Reflects the most significant bit (MSB) of the result. If the MSB is 1, the number is
interpreted as negative in two's complement.
True if the MSB of the result is 1.
False if the MSB of the result is 0.

Parity Flag (PF) (bit 2)
Indicates the parity (even or odd) of the number of 1 bits in the lower 8 bits of the result.
It is set to true if the lower 8 bits (LSB) of the result contain an even number of 1s.
It is set to false if the lower 8 bits (LSB) of the result contain an odd number of 1s.

Auxiliary Carry Flag (AF) (bit 4)
Set if an arithmetic operation generates a carry or a borrow out of bit
3 of the result; cleared otherwise. This flag is used in binary-coded decimal (BCD)
arithmetic

Systemcall

interface between user space application and kernel. 


argc = command line argument count
argv = command line argument variables


## Pwndbg Commands
```python
# Next Instruction
ni

# print virtual memory maps 
vmmap

# Continue execution of the program
Countinue

# get infomation of functions compiled C binary, (use before running) 
info function

# Disassemble the function
disass\disassemble function_name

# Break into a specific address of the binary, "b"=shortcut
b\break *address
b\break function_name

# To Step into another function 
si 

# To Step out of another function
sn

x/bs address
```

``` c
   0x00000000004011c4 <+0>:	push   rbp
   0x00000000004011c5 <+1>:	mov    rbp,rsp
   0x00000000004011c8 <+4>:	sub    rsp,0x20
```

These create space for local variables or arguments. Creates Stack Frame

leave -> destroys the stack frame





# Manual Reversing

Using Push or Pop changes the values in ESP
system_call is a function  

## Ghidra Basics

![[Pasted image 20261209133955.png]]

### **1. Program Trees (Green Box)**

- Shows the **memory layout** of the binary as organized by sections.
- Each section (e.g., `.text`, `.data`, `.bss`, `.got`) represents a different part of the program’s memory space.
- Useful for understanding how data and code are segmented critical for exploit development or analyzing memory corruption vulnerabilities.
- You can expand each section to see what’s inside (functions, variables, strings).

### **2. Symbol Tree (Blue Box)**

- Acts as a **symbolic navigation pane** for functions, imports, exports, labels, classes, and namespaces.
- Think of it like an index: if you want to jump directly to `main()`, `printf`, or any imported library function, find it here and double-click.
- “Imports” = external functions called from libraries (like `kernel32.dll` on Windows and  `libc.so` on Linux).
- “Exports” = functions this binary makes available to others (rare in executables, common in DLLs).
- “Functions” = all detected functions in the binary, including user-defined and library calls.

### **3. Listing Pane (Red Box) – The Core Disassembly View**

- Displays the **raw disassembled machine code** in assembly language.
- Each line contains:
    - **Memory Address**: e.g., `0804850c`  where this instruction lives in memory. If the binary is not PIE (Position Independent Executable), these addresses are fixed.
    - **Offset (if PIE)**: Sometimes shown as `+0x...` relative to base address.
    - **Machine Code (Bytes)**: e.g., `83 ec 14` the actual bytes executed by the CPU.
    - **Assembly Instruction**: e.g., `SUB ESP,0x14`  human-readable version of the machine code.
    - **Comments / XREFs**: Cross-references to other parts of code or data (e.g., `XREF` means something points here).

### **4. Decompiler Pane (Yellow Box) – Pseudo-Code View**

- Translates assembly instructions into **C-like pseudo-code**.
- Not original source code it’s reconstructed by Ghidra based on patterns in the assembly.
- Variables are often named generically (`local_414`, `iVar1`) unless you rename them yourself.
- Shows logic clearly: loops, conditionals (`if`, `for`), function calls (`printf`, `scanf`), and stack usage.
- You can click any line here to jump back to the corresponding assembly in the Listing pane.  
      
      
    
- #### **5. Data Types Pane (Purple Box)**
    
    - Manages **custom and built-in data types** used in the program.
    - “BuiltInTypes” = default C types like `int`, `char`, `void*`.
    - “passcode” = custom data types defined for _this specific binary_ (often created manually or during analysis).
    - “generic_clib” = standard library types (e.g., `FILE`, `struct tm`).
      
      

## Keybind

L => after selecting the variable, change the name of the undefined variable

Ctrl + L => Change the data type, used when ghidra cannot find data type.

Ctrl + Shift + G => Patch program instruction, variables and checks.

";" => add inline comment in pseudo code.

