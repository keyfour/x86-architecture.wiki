Welcome to the x86-architecture wiki!

    ██╗  ██╗ █████╗  ██████╗        █████╗ ██████╗  ██████╗██╗  ██╗
    ╚██╗██╔╝██╔══██╗██╔════╝       ██╔══██╗██╔══██╗██╔════╝██║  ██║
     ╚███╔╝ ╚█████╔╝███████╗ █████╗███████║██████╔╝██║     ███████║
     ██╔██╗ ██╔══██╗██╔═══██╗╚════╝██╔══██║██╔══██╗██║     ██╔══██║
    ██╔╝ ██╗╚█████╔╝╚██████╔╝      ██║  ██║██║  ██║╚██████╗██║  ██║
    ╚═╝  ╚═╝ ╚════╝  ╚═════╝       ╚═╝  ╚═╝╚═╝  ╚═╝ ╚═════╝╚═╝  ╚═╝

# Contents

* [Basic Architecture](#basic-architecture)
    * [Bit and Byte Order](#bit-and-byte-order)
        * [Data Structure](#data-structure)
    * [Segmented Adressing](#segmented-addressing)
    * [Modes of Operations](#modes-of-operations)
        * [Protected Mode](#protected-mode)
        * [Real-address Mode](#real-address-mode)
        * [System Management Mode](#system-management-mode)
    * [Memory Models](#memory-models)
        * [Flat memory model](#flat-memory-model)
        * [Segmented memory model](#segmented-memory-model)
        * [Real-address mode memory model](#real-address-mode-memory-model)
* [Registers](#registers)
    * [General-purpose registers](#general-purpose-registers)
    * [Segment Registers](#segment-registers)
* [Instructions](#instructions)
    * [General-purpose instructions](#general-purpose-instructions)
        * [Data Transfer Instructions](#data-transfer-instructions)
        * [Binary Arithmetic Instructions](#binary-arithmetic-instructions)
* [Appendix of Tables](#appendix-of-tables)
* [References](#references)

#Basic Architecture

## Bit and Byte Order

> “little endian” - the bytes of a word are numbered starting from the least significant byte

### Data Structure

#### Table 1. Bit and Byte Order [ [csv][3] ]

| Highest Address | 32  24  | 23  16  | 15  8   | 7  0    | ← Bit Offset      |                    |
|-----------------|---------|---------|---------|---------|-------------------|--------------------|
|                 | Byte 31 | Byte 30 | Byte 29 | Byte 28 | **28**            |                    |
|                 | Byte 27 | Byte 26 | Byte 25 | Byte 24 | **24**            |                    |
|                 | Byte 23 | Byte 22 | Byte 21 | Byte 20 | **20**            |                    |
|                 | Byte 19 | Byte 18 | Byte 17 | Byte 16 | **16**            |                    |
|                 | Byte 15 | Byte 14 | Byte 13 | Byte 12 | **12**            |                    |
|                 | Byte 11 | Byte 10 | Byte 9  | Byte 8  | **8**             |                    |
|                 | Byte 7  | Byte 6  | Byte 5  | Byte 4  | **4**             |                    |
|                 | Byte 3  | Byte 2  | Byte 1  | Byte 0  | **0**             |                    |
|                 |         |         |         |         | **↑ Byte Offset** | **Lowest Address** |

## Segmented Addressing

There is possible to use *segmented addressing* - a form of addressing where a program may have many
independent address spaces, called **segments**. For example, a program can store its instructions and stack
in separate segments. Code addresses would always refer to the code space with instructions, and stack a
ddresses would always refer to the stack space.

> Segment-register:Byte-address

## Modes of Operations

### Protected Mode

This mode is the native state of the processor.  A segment can have any size, from 1 byte to 4GB.
The OS defines the size of each segment, and now each segment can have limitations (read, write, execute on or off).
This allows the OS to "protect" the memory. In addition, there are 4 levels of authority (0 to 3, 0 = highest), so,
for example, when a user application runs in level 3, it cannot touch the OS which runs at level 0. Among the
capabilities of protected mode is the ability to directly execute “real-address mode” 8086 software in a protected,
multi-tasking environment. This feature is called virtual-8086 mode, although it is not actually a processor mode.
Virtual-8086 mode is actually a protected mode attribute that can be enabled for any task.

### Real-address Mode

This mode implements the programming environment of the Intel 8086 processor with
extensions (such as the ability to switch to protected or system management mode).
The processor is placed in real-address mode following power-up or a reset. In Real mode,
everything is 16 bits. The entire memory is not accessed with an absolute index from 0,
but it is divided into segments. Each segment represents the actual offset from 0,
multiplied by 16. To this segment, an offset value can be added to refer to a distance
from the start of this segment

### System Management Mode

This mode provides an operating system or executive with a transparent mechanism for
implementing platform-specific functions such as power management and system security.
The processor enters SMM when the external SMM interrupt pin (SMI#) is activated or an SMI is
received from the advanced programmable interrupt controller (APIC).
In SMM, the processor switches to a separate address space while saving the basic context of the currently
running program or task. SMM-specific code may then be executed transparently. Upon returning from SMM,
the processor is placed back into its state prior to the system management interrupt.

## Memory Models

The linear address space can be paged when using the flat or segmented model.

### Flat memory model

                                   ┌────────────────┐
                                   │                │
                                   │                │
     Linear Address                │                │
    ┌────────────────┐             ├────────────────┤
    │                ├────────────▶│                │
    └────────────────┘             ├────────────────┤
                                   │                │
                                   │                │
                          Linear   │                │
                          Address  │                │
                          Space    │                │
                                   └────────────────┘

Memory appears to a program as a single, continuous address space. Code, data, and stacks
are all contained in this address space.

### Segmented memory model

                                                                                       ┌────────────────┐
                                                                                       │                │
                                                                                       │                │
                                                                ┌─────────────────────▶│                │
                                                                │                      │                │
                                                                │                      ├────────────────┤
                                                                │                      │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
                                                        ┌───────┴────────┐             │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
                                                        │                │             ├────────────────┤
                                                        │                │             │                │
                                                   ┌────┴───────────┐    │     ┌──────▶│                │
                                                   │                │    │     │       │                │
                                       Segments    │                │    │     │       │                │
                                              ┌────┴───────────┐    ├────┘     │       ├────────────────┤
                                              │                │    ├──────────┘       │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
                                              │                │    │                  │▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓│
                Offset (effective address)    │                ├────┘                  ├────────────────┤
               ┌────────────────┐             ├────────────────┤             Linear    │                │
               │                ├────────────▶│                │             Address   │                │
    Logical    └────────────────┘             ├────────────────┤             Space     │                │
    Address                                   │                │                       ├────────────────┤
                Segment Selector              │                ├──────────────────────▶│                │
               ┌────────────────┐             │                │                       ├────────────────┤
               │                ├────────────▶└────────────────┘                       │                │
               └────────────────┘                                                      └────────────────┘

Memory appears to a program as a group of independent address spaces
called segments. Code, data, and stacks are typically contained in separate segments. To address a byte in a
segment, a program issues a logical address. This consists of a segment selector and an offset (logical
addresses are often referred to as far pointers). The segment selector identifies the segment to be accessed
and the offset identifies a byte in the address space of the segment.

### Real-address mode memory model

                                                            ┌────────────────┐
                                                            │                │
                                                            │                │
                                                            │                │
                                                            │                │
                                                            ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
                                                            │                │
                                                            │                │
                                             Linear Address │                │
                                             Space Devided  │                │
                Offset (effective address)   Into Equals    ├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
               ┌────────────────┐            Sized Segments ├────────────────┤
               │                ├──────────────────────────▶│                │
    Logical    └────────────────┘                           ├────────────────┤
    Address                                                 │                │
                Segment Selector                      ┌────▶├┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┄┤
               ┌────────────────┐                     │     │                │
               │                ├─────────────────────┘     │                │
               └────────────────┘                           │                │
                                                            │                │
                                                            └────────────────┘

The real-address mode uses a specific implementation of segmented memory in which the linear address space for the
program and the operating system/executive consists of an array of segments of up to 64 KBytes in size each.
The maximum size of the linear address space in real-address mode is 2²° bytes.

# Registers

## General-purpose registers

The 32-bit general-purpose registers EAX, EBX, ECX, EDX, ESI, EDI, EBP, and ESP are provided for holding the
following items:

* Operands for logical and arithmetic operations
* Operands for address calculations
* Memory pointers

#### Table 2. General-purpose registers [ [csv][5] ]

| 31 16 | 15 8 | 7 0 | 16-bit | 32-bit | Special uses (32-bit)                     |
|-------|------|-----|--------|--------|-------------------------------------------|
|       | AH   | AL  | AX     | EAX    | Accumulator for operands and results data |
|       | BH   | BL  | BX     | EBX    | Pointer to data in the DS segment         |
|       | CH   | CL  | CX     | ECX    | Counter for string and loop operations    |
|       | DH   | DL  | DX     | EDX    | I/O pointer                               |

#### Table 3. General-purpose registers [ [csv][6] ]

| 31 0 | 15 0 | 32-bit | Special uses                                                                                                                  |
|------|------|--------|-------------------------------------------------------------------------------------------------------------------------------|
|      | BP   | EBP    | Pointer to data on the stack (in the SS segment)                                                                              |
|      | SI   | ESI    | Pointer to data in the segment pointed to by the DS register; <br>source pointer for string operations                        |
|      | DI   | EDI    | Pointer to data (or destination) in the segment pointed to by <br>the ES register; destination pointer for string operations  |
|      | SP   | ESP    | Stack pointer (in the SS segment)                                                                                             |

## Segment Registers

The segment registers (CS, DS, SS, ES, FS, and GS) hold 16-bit segment selectors. A segment selector is a special
pointer that identifies a segment in memory. To access a particular segment in memory, the segment selector for
that segment must be present in the appropriate segment register.

                                               Linear Address
                                              Space for Program
                                              ┌────────────────┐
                                              │                │
                                              │                │
                                              │   Overlapping  │
    Segment Registers                         │    Segments    │
    ┌────────────────┐                        │    of up to    │
    ├────────────────┤CS ────┐                │    4 GBytes    │
    ├────────────────┤DS ────┤                │  Beginning at  │
    ├────────────────┤SS ────┤                │    Address 0   │
    ├────────────────┤ES ────┤                │                │
    ├────────────────┤FS ────┤                │                │
    └────────────────┘GS ────┴───────────────▶└────────────────┘

When using the flat (unsegmented) memory model, segment registers are loaded with segment
selectors that point to overlapping segments, each of which begins at address 0 of the linear address space.
These overlapping segments then comprise the linear address space for the program. Typically, two
overlapping segments are defined: one for code and another for data and stacks. The CS segment register points
to the code segment and all the other segment registers point to the data and stack segment.

                                         ┌────────────────┐
                                         │  Code Segment  │
                                         │  ┌─────────────┴──┐
                                         │  │  Data Segment  │
                                         │  │  ┌─────────────┴──┐
    Segment Registers                    │  │  │ Stack Segment  │
    ┌────────────────┐            ┌─────▶└──┤  │                │
    ├────────────────┤CS ─────────┘         │  │                │
    ├────────────────┤DS ──────────────────▶└──┤                │
    ├────────────────┤SS ────────────────┐     │                │
    ├────────────────┤ES ─────────────┐  └────▶└────────────────┘
    ├────────────────┤FS ─────────┐   │
    └────────────────┘GS ─────┐   │   │  ┌────────────────┐
                              │   │   │  │  Data Segment  │
                              │   │   │  │  ┌─────────────┴──┐
                              │   │   │  │  │  Data Segment  │
                              │   │   │  │  │  ┌─────────────┴──┐
                              │   │   │  │  │  │ Data Segment   │
                              │   │   └─▶└──┤  │                │
                              │   │         │  │                │
                              │   └────────▶└──┤                │
                              │                │                │
                              └───────────────▶└────────────────┘

When using the segmented memory model, each segment register is ordinarily loaded with a different segment
selector so that each segment register points to a different segment within the linear address space.
At any time, a program can thus access up to six segments in the linear address space. To access a
segment not pointed to by one of the segment registers, a program must first load the segment selector for the
segment to be accessed into a segment register.

Each of the segment registers is associated with one of three types of storage: code, data, or stack.

The register contains the segment selector for the **code segment**, where the instructions being executed are
stored. The processor fetches instructions from the code segment, using a logical address that consists of the
segment selector in the CS register and the contents of the EIP register. The EIP register contains the offset within
the code segment of the next instruction to be executed. The CS register cannot be loaded explicitly by an application
program. Instead, it is loaded implicitly by instructions or internal processor operations that change program
control (such as, procedure calls, interrupt handling, or task switching).

The DS, ES, FS, and GS registers point to four **data segments**. The availability of four data segments permits
efficient and secure access to different types of data structures.

The SS register contains the segment selector for the stack **segment**, where the procedure stack is stored for the
program, task, or handler currently being executed. All stack operations use the SS register to find the stack
segment. Unlike the CS register, the SS register can be loaded explicitly, which permits application programs to set
up multiple stacks and switch among them.

## EFLAGS Register

#### Table 4. EFLAGS registers [ [csv][8] ]

Bit Offset  |  Value  |  Name                             |  Type     |  Description
------------|---------|-----------------------------------|-----------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------
31          |  0      |  Reserved                         |           |
30          |  0      |  Reserved                         |           |
29          |  0      |  Reserved                         |           |
28          |  0      |  Reserved                         |           |
27          |  0      |  Reserved                         |           |
26          |  0      |  Reserved                         |           |
25          |  0      |  Reserved                         |           |
24          |  0      |  Reserved                         |           |
23          |  0      |  Reserved                         |           |
22          |  0      |  Reserved                         |           |
21          |  ID     |  ID Flag                          |  System   |  The ability of a program to set or clear this flag indicates support for the CPUID instruction.
20          |  VIP    |  Virtual Interrupt Pending        |  System   |  Set to indicate that an interrupt is pending; clear when no interrupt is pending.
19          |  VIF    |  Virtual Interrupt Flag           |  System   |  Virtual image of the IF flag. Used in conjunction with the VIP flag.
18          |  AC     |  Aligment Control/Access Control  |  System   |  If the AM bit is set in the CR0 register, alignment checking of user-mode data accesses is enabled if and only if this flag is 1.
17          |  VM     |  Virtual-8086 Mode                |  System   |  Set to enable virtual-8086 mode; clear to return to protected mode without virtual-8086 mode semantics.
16          |  RF     |  Resume Flag                      |  System   |  Controls the processor’s response to debug exceptions.
15          |  0      |  Reserved                         |           |
14          |  NT     |  Nested Task                      |  System   |  Controls the chaining of interrupted and called tasks. Set when the current task is linked to the previously executed task; cleared when the current task is not linked to another task.
13          |  IOPL   |  I/O Privilege Level              |  System   |  Indicates the I/O privilege level of the currently running program or task. The current privilege level (CPL) of the currently running program or task must be less than or equal to the I/O privilege level to access the I/O address space. The POPF and IRET instructions can modify this field only when operating at a CPL of 0.
12          |         |                                   |           |
11          |  OF     |  Overflow Flag                    |  Status   |  Set if the integer result is too large a positive number or too small a negative number (excluding the sign-bit) to fit in the destination operand; cleared otherwise. This flag indicates an overflow condition for signed-integer (two’s complement) arithmetic.
10          |  DF     |  Direction Flag                   |  Control  |  Setting the DF flag causes the string instructions to auto-decrement (to process strings from high addresses to low addresses). Clearing the DF flag causes the string instructions to auto-increment (process strings from low addresses to high addresses).
9           |  IF     |  Interrupt Enable Flag            |  System   |  Controls the response of the processor to maskable interrupt requests. Set to respond to maskable interrupts; cleared to inhibit maskable interrupts.
8           |  TF     |  Trap Flag                        |  System   |  Set to enable single-step mode for debugging; clear to disable single-step mode.
7           |  SF     |  Sign Flag                        |  Status   |  Set equal to the most-significant bit of the result, which is the sign bit of a signed integer. (0 indicates a positive value and 1 indicates a negative value.)
6           |  ZF     |  Zero Flag                        |  Status   |  Set if the result is zero; cleared otherwise.
5           |  0      |  Reserved                         |           |
4           |  AF     |  Auxiliary Carry Flag             |  Status   |  Set if an arithmetic operation generates a carry or a borrow out of bit 3 of the result; cleared otherwise. This flag is used in binary-coded decimal (BCD) arithmetic.
3           |  0      |  Reserved                         |           |
2           |  PF     |  Parity Flag                      |  Status   |  Set if the least-significant byte of the result contains an even number of 1 bits;cleared otherwise.
1           |  0      |  Reserved                         |           |
0           |  CF     |  Carry Flag                       |  Status   |  Set if an arithmetic operation generates a carry or a borrow out of the mostsignificant bit of the result; cleared otherwise.This flag indicates an overflow condition forunsigned-integer arithmetic.It is also used in multiple-precision arithmetic.

# Instructions

## General-purpose instructions

### Data Transfer Instructions

#### Table 5. Data Transfer Instructions [ [csv][9] ]

| Instruction   | Description                                                                                                                                                     |
|---------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|
| MOV           | Move data between general-purpose registers; move data between memory and generali-purpose, or segment registers; move immediates to general-purpose registers. |
| CMOVE/CMOVZ   | Conditional move if equal/Conditional move if zero.                                                                                                             |
| CMOVNE/CMOVNZ | Conditional move if not equal/Conditional move if not zero.                                                                                                     |
| CMOVA/CMOVNBE | Conditional move if above/Conditional move if not below or equal.                                                                                               |
| CMOVAE/CMOVNB | Conditional move if above or equal/Conditional move if not below.                                                                                               |
| CMOVB/CMOVNAE | Conditional move if below/Conditional move if not above or equal.                                                                                               |
| CMOVBE/CMOVNA | Conditional move if below or equal/Conditional move if not above.                                                                                               |
| CMOVG/CMOVNLE | Conditional move if greater/Conditional move if not less or equal.                                                                                              |
| CMOVGE/CMOVNL | Conditional move if greater or equal/Conditional move if not less.                                                                                              |
| CMOVL/CMOVNGE | Conditional move if less/Conditional move if not greater or equal.                                                                                              |
| CMOVLE/CMOVNG | Conditional move if less or equal/Conditional move if not greater.                                                                                              |
| CMOVC         | Conditional move if carry.                                                                                                                                      |
| CMOVNC        | Conditional move if not carry.                                                                                                                                  |
| CMOVO         | Conditional move if overflow.                                                                                                                                   |
| CMOVNO        | Conditional move if not overflow.                                                                                                                               |
| CMOVS         | Conditional move if sign (negative).                                                                                                                            |
| CMOVNS        | Conditional move if not sign (non-negative).                                                                                                                    |
| CMOVP/CMOVPE  | Conditional move if parity/Conditional move if parity even.                                                                                                     |
| CMOVNP/CMOVPO | Conditional move if not parity/Conditional move if parity odd.                                                                                                  |
| XCHG          | Exchange.                                                                                                                                                       |
| BSWAP         | Byte swap.                                                                                                                                                      |
| XADD          | Exchange and add.                                                                                                                                               |
| CMPXCHG       | Compare and exchange.                                                                                                                                           |
| CMPXCHG8B     | Compare and exchange 8 bytes.                                                                                                                                   |
| PUSH          | Push onto stack.                                                                                                                                                |
| POP           | Pop off of stack.                                                                                                                                               |
| PUSHA/PUSHAD  | Push general-purpose registers onto stack.                                                                                                                      |
| POPA/POPAD    | Pop general-purpose registers from stack.                                                                                                                       |
| CWD/CDQ       | Convert word to doubleword/Convert doubleword to quadword.                                                                                                      |
| CBW/CWDE      | Convert byte to word/Convert word to doubleword in EAX register.                                                                                                |
| MOVSX         | Move and sign extend

### Binary Arithmetic Instructions

#### Table 6. Binary Arithmetic Instructions [ [csv][10] ]

Instruction  |   Description
-------------|--------------------------------------
ADCX         |   Unsigned integer add with carry.
ADOX         |   Unsigned integer add with overflow.
ADD          |   Integer add.
ADC          |   Add with carry.
SUB          |   Subtract.
SBB          |   Subtract with borrow.
IMUL         |   Signed multiply.
MUL          |   Unsigned multiply.
IDIV         |   Signed divide.
DIV          |   Unsigned divide.
INC          |   Increment.
DEC          |   Decrement.
NEG          |   Negate.
CMP          |   Compare.

#Appendix of Tables

* [Table 1. Bit and Byte Order](#table-1-bit-and-byte-order--csv-)
* [Table 2. General-purpose registers](#table-2-general-purpose-registers--csv-)
* [Table 3. General-purpose registers](#table-3-general-purpose-registers--csv-)
* [Table 4. EFLAGS registers](#table-4-eflags-registers--csv-)
* [Table 5. Data Transfer Instructions](#table-5-data-transfer-instructions--csv-)
* [Table 6. Binary Arithmetic Instructions](#table-6-binary-arithmetic-instructions--csv-)

#References

1. [Intel® 64 and IA-32 Architectures Software Developer’s Manual][1] (PDF)
2. [The Real, Protected, Long mode assembly tutorial for PCs][4]
3. [x86 Instruction Set Reference][11]

[1]: http://www.intel.com/content/dam/www/public/us/en/documents/manuals/64-ia-32-architectures-software-developer-manual-325462.pdf "Intel® 64 and IA-32 Architectures Software Developer’s Manual"
[2]: http://www.intel.com/content/dam/www/public/us/en/documents/manuals/64-ia-32-architectures-optimization-manual.pdf "Intel® 64 and IA-32 Architectures Optimization Reference Manual"
[3]: tables/bit_and_byte_order.csv "Bit and Byte Order download"
[4]: http://www.codeproject.com/Articles/45788/The-Real-Protected-Long-mode-assembly-tutorial-for "The Real, Protected, Long mode assembly tutorial for PCs"
[5]: tables/gen_purp_registers_part_1.csv "General-purpose registers"
[6]: tables/gen_purp_registers_part_2.csv "General-purpose registers"
[7]: http://wiki.osdev.org "The OSDev Wiki"
[8]: tables/eflags_register.csv
[9]: tables/data_transfer_instructions.csv
[10]: tables/binary_arithmetic_instructions.csv "Binary Arithmetic Instructions Download"
[11]: http://x86.renejeschke.de/ "x86 Instruction Set Reference"
