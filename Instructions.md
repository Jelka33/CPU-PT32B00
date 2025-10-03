# PT32B00 CPU Architecture

# Instructions

The PT32B00 architecture has 44 instructions. All instructions are 4
bytes (32 bits) long and some are followed by another 4 bytes immediate value.
The first byte is the opcode defining which instruction the processor has to
perform and the rest are parameters. If the instruction is 4 or 8 bytes long,
depends if the instruction is using a 32-bit immediate. Because of this fixed length,
implementations can expect all instructions to be aligned to addresses divisible
by 4.

## The list of the instructions

- (0x00) <b>NOP</b><br/>
No operation is performed.

- <b>ADD</b>
    - (0x01) <b>ADD-RR</b><br/>
    Two arithmetic registers are added and saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x02) <b>ADD-R32</b><br/>
    A 32-bit immediate is added to an arithmetic register and saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x03) <b>ADD-R16</b><br/>
    A 16-bit immediate is added to an arithmetic register and saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>ADC</b>
    - (0x04) <b>ADC-RR</b><br/>
    Two arithmetic registers are added and saved back in an arithmetic register.
    One is added on top if the Carry flag was set.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x05) <b>ADC-R32</b><br/>
    A 32-bit immediate is added to an arithmetic register and saved back in an arithmetic register.
    One is added on top if the Carry flag was set.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x06) <b>ADC-R16</b><br/>
    A 16-bit immediate is added to an arithmetic register and saved back in an arithmetic register.
    One is added on top if the Carry flag was set.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>SUB</b>
    - (0x07) <b>SUB-RR</b><br/>
    Two arithmetic registers are subtracted and saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x08) <b>SUB-R32</b><br/>
    A 32-bit immediate is subtracted from an arithmetic register and saved back
    in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x09) <b>SUB-R16</b><br/>
    A 16-bit immediate is subtracted from an arithmetic register and saved back
    in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>SBB</b>
    - (0x0A) <b>SBB-RR</b><br/>
    Two arithmetic registers are subtracted and saved back in an arithmetic register.
    One is subtracted additionally if the Carry flag was set.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x0B) <b>SBB-R32</b><br/>
    A 32-bit immediate is subtracted from an arithmetic register and saved back
    in an arithmetic register.
    One is subtracted additionally if the Carry flag was set.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x0C) <b>SBB-R16</b><br/>
    A 16-bit immediate is subtracted from an arithmetic register and saved back
    in an arithmetic register.
    One is subtracted additionally if the Carry flag was set.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>MUL</b>
    - (0x0D) <b>MUL-RR</b><br/>
    Two arithmetic registers are multiplied and the lower 32 bits of the 64 bit
    result are saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x0E) <b>MUL-R32</b><br/>
    An arithmetic register is multiplied with a 32-bit immediate and the lower 32 bits
    of the 64 bit result are saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>UMUL</b>
    - (0x0F) <b>UMUL-RR</b><br/>
    Two arithmetic registers are multiplied and the 64 bit result is saved back
    in two arithmetic registers.<br/>
    The numbers are treated as unsigned.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x10) <b>UMUL-R32</b><br/>
    An arithmetic register is multiplied with a 32-bit immediate and the 64 bit result
    is saved back in two arithmetic registers.<br/>
    The numbers are treated as unsigned.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>SMUL</b>
    - (0x11) <b>SMUL-RR</b><br/>
    Two arithmetic registers are multiplied and the 64 bit result is saved back
    in two arithmetic registers.<br/>
    The numbers are treated as unsigned.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x12) <b>SMUL-R32</b><br/>
    An arithmetic register is multiplied with a 32-bit immediate and the 64 bit result
    is saved back in two arithmetic registers.<br/>
    The numbers are treated as unsigned.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>AND</b>
    - (0x13) <b>AND-RR</b><br/>
    A Boolean AND is performed bitwise between two arithmetic registers and the result
    is saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x14) <b>AND-R32</b><br/>
    A Boolean AND is performed bitwise between an arithmetic register and
    a 32-bit immediate and the result is saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>OR</b>
    - (0x15) <b>OR-RR</b><br/>
    A Boolean OR is performed bitwise between two arithmetic registers and the result
    is saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x16) <b>OR-R32</b><br/>
    A Boolean OR is performed bitwise between an arithmetic register and
    a 32-bit immediate and the result is saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>XOR</b>
    - (0x17) <b>XOR-RR</b><br/>
    A Boolean XOR is performed bitwise between two arithmetic registers and the result
    is saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x18) <b>XOR-R32</b><br/>
    A Boolean XOR is performed bitwise between an arithmetic register and
    a 32-bit immediate and the result is saved back in an arithmetic register.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- (0x19) <b>SHR</b><br/>
An arithmetic register is logically shifted up to 31 bits to the right and the result
is saved back in an arithmetic register.<br/>
Updates Zero, Carry, Overflow and Sign flags.

- (0x1A) <b>SAR</b><br/>
An arithmetic register is arithmetically shifted up to 31 bits to the right and the result
is saved back in an arithmetic register.<br/>
Updates Zero, Carry, Overflow and Sign flags.

- <b>CMP</b>
    - (0x1B) <b>CMP-RR</b><br/>
    Two arithmetic registers are subtracted and the result is ignored. Used for
    comparison before conditional jumps.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x1C) <b>CMP-R32</b><br/>
    A 32-bit immediate is subtracted from an arithmetic register and the result is ignored.
    Used for comparison before conditional jumps.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- <b>MOV</b>
    - (0x1D) <b>MOV-RR</b><br/>
    Copies one register's value into another.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

    - (0x1E) <b>MOV-R32</b><br/>
    Sets a register's value to the 32-bit immediate.<br/>
    Updates Zero, Carry, Overflow and Sign flags.

- (0x1F) <b>LOAD</b><br/>
Gets the value at the specified memory address and saves it into an arithmetic register.<br/>
There are 5 addressing modes to specify an address:
    - a 32-bit immediate
    - an arithmetic register's value shifted left by up to 3 bits, i.e. multiplied
    by 1, 2, 4 or 8
    - a 32-bit immediate added with an arithmetic register's value which can be
    shifted as above
    - an arithmetic register's value added to another arithmetic registers value
    which can be shifted as above
    - a 32-bit immediate added to an arithmetic register's value added to another
    arithmetic registers value which can be shifted as above

    Or represented in a notation:
    - imm32
    - R1 * x; where x = 1, 2, 4 or 8
    - imm32 + R1 * x; where x = 1, 2, 4 or 8
    - R1 * x + R2; where x = 1, 2, 4 or 8
    - imm32 + R1 * x + R2; where x = 1, 2, 4 or 8

    If an addressing mode that uses 32-bit immediate is used, the instruction is
    8 bytes long, otherwise 4.

    Updates Zero, Carry, Overflow and Sign flags.

- (0x20) <b>STORE</b><br/>
Saves the value of an arithmetic register at the specified memory address.<br/>
There are 5 addressing modes to specify an address:
    - a 32-bit immediate
    - an arithmetic register's value shifted left by up to 3 bits, i.e. multiplied
    by 1, 2, 4 or 8
    - a 32-bit immediate added with an arithmetic register's value which can be
    shifted as above
    - an arithmetic register's value added to another arithmetic registers value
    which can be shifted as above
    - a 32-bit immediate added to an arithmetic register's value added to another
    arithmetic registers value which can be shifted as above

    Or represented in a notation:
    - imm32
    - R1 * x; where x = 1, 2, 4 or 8
    - imm32 + R1 * x; where x = 1, 2, 4 or 8
    - R1 * x + R2; where x = 1, 2, 4 or 8
    - imm32 + R1 * x + R2; where x = 1, 2, 4 or 8

    If an addressing mode that uses 32-bit immediate is used, the instruction is
    8 bytes long, otherwise 4.

- <b>PUSH</b>
    - (0x21) <b>PUSH-R</b><br/>
    Decreases the stack pointer by 4 and saves the arithmetic register's value at that
    memory address.<br/>

    - (0x22) <b>PUSH-32</b><br/>
    Decreases the stack pointer by 4 and saves the 32-bit immediate at that memory address.<br/>

- (0x23) <b>POP</b><br/>
Increases the stack pointer by 4. It is also possible to first load the value
from the memory address in the stack pointer into an arithmetic register before
the increase.<br/>
Updates Zero, Carry, Overflow and Sign flags if the value is loaded.

- (0x24) <b>JMP</b><br/>
    Updates the program counter register and thus "jumps" to a different part of code.
    There are 3 parts to this instruction:
    - is the jump absolute or relative?
    - what kind of jump to perform?
    - is the jump conditional?

    If the jump is absolute the processor will load a 32-bit immediate address
    into the program counter. A relative jump will add a signed 16-bit offset to
    the program counter. A relative jump instruction is always 4 bytes long and
    thus the program counter contains the current address plus 4.

    When entering or exiting a subroutine, the processor has to jump to the desired
    address in memory, but it also has to save and load the return address from the stack.
    The JMP instruction has a regular mode where the program counter just gets
    swapped for the new one, a "call" mode where the return address gets pushed to
    the stack before performing a jump and a "return" mode where the return address
    gets popped from the stack and load into the program counter.

    A jump can be unconditional, meaning it is always performed, or conditional,
    requiring a specific condition to be met. If the condition is not met, it is
    treated as a NOP. The possible conditions are:
    - the Carry flag is set
    - the Carry flag is not set
    - the Overflow flag is set
    - the Overflow flag is not set
    - the Sign flag is set
    - the Sign flag is not set
    - the Zero flag is set (also means the compared numbers are equal)
    - the Zero flag is not set (also means the compared numbers are unequal)
    - the compared (signed) number is greater than the other
    - the compared (signed) number is greater or equal to the other
    - the compared (signed) number is lower than the other
    - the compared (signed) number is lower or equal to the other
    - the compared (unsigned) number is above the other
    - the compared (unsigned) number is above or equal to the other
    - the compared (unsigned) number is below the other
    - the compared (unsigned) number is below or equal to the other

- (0x25) <b>INT</b><br/>
Interrupts the processor with the specified interrupt vector. If interrupts are
enabled and an interrupt service routine (ISR) for this interrupt vector is present,
the processor will push the flags register, followed by the program counter and
swap it for the address of the ISR. For more info read about [interrupts](Interrupts.md).

- (0x26) <b>IRET</b><br/>
Pops the program counter and the flags from the stack and returns to the normal
execution of the code.

- (0x27) <b>HLT</b><br/>
Halts the processor until an interrupt occurs. If interrupts are disabled or
no ISR is marked as present, the processor will stay halted until reset from the outside.

- (0x28) <b>IN</b><br/>
Reads data from the specified port IO's port and saves it in an arithmetic register.<br/>
Updates Zero, Carry, Overflow and Sign flags.

- (0x29) <b>OUT</b><br/>
Sends data from an arithmetic register to the specified port IO's port.

- (0x2A) <b>CLI</b><br/>
Disables interrupts.

- (0x2B) <b>STI</b><br/>
Enables interrupts.

## Instruction encodings

In the following graphs every instruction is represented as a 32-bit number
divided into the opcode and other parameters. Even though the processor is
little-endian, the encodings are stored in big-endian order, so e.g. the bits
31 to 24 are saved in the first byte and the bits 7 to 0 in the fourth.
The 32-bit immediates are little-endian.

### NOP, IRET, HLT, CLI, STI
<img src="imgs/instruction_encodings_cat0.svg" />

<br/>
Except for the opcode the whole instruction should only contain zeros.

### ADD-RR, ADC-RR, SUB-RR, SBB-RR, MUL-RR, AND-RR, OR-RR, XOR-RR, CMP-RR
<img src="imgs/instruction_encodings_cat1.svg" />

<br/>
Reg 1 is the arithmetic register index where the result will be saved to.<br/>
Reg 2 is the arithmetic register index of the first operand.<br/>
Reg 3 is the arithmetic register index of the second operand.

Note: CMP-RR does not use Reg 1 as it does not save any results.

### UMUL-RR, SMUL-RR
<img src="imgs/instruction_encodings_cat1a.svg" />

<br/>
Reg 1 is the arithmetic register index where the higher 32-bits of the result will be saved to.<br/>
Reg 2 is the arithmetic register index where the lower 32-bits of the result will be saved to.<br/>
Reg 3 is the arithmetic register index of the first operand.<br/>
Reg 4 is the arithmetic register index of the second operand.

### ADD-R32, ADC-R32, SUB-R32, SBB-R32, MUL-R32, AND-R32, OR-R32, XOR-R32, CMP-R32
<img src="imgs/instruction_encodings_cat3.svg" />

<br/>
Reg 1 is the arithmetic register index where the result will be saved to.<br/>
Reg 2 is the arithmetic register index of the first operand.<br/>
The instruction is followed by a 32-bit immediate.

### UMUL-R32, SMUL-R32
<img src="imgs/instruction_encodings_cat3a.svg" />

<br/>
Reg 1 is the arithmetic register index where the higher 32-bits of the result will be saved to.<br/>
Reg 2 is the arithmetic register index where the lower 32-bits of the result will be saved to.<br/>
Reg 3 is the arithmetic register index of the first operand.<br/>
The instruction is followed by a 32-bit immediate.

### ADD-R16, ADC-R16, SUB-R16, SBB-R16
<img src="imgs/instruction_encodings_cat2.svg" />

<br/>
Reg 1 is the arithmetic register index where the result will be saved to.<br/>
Reg 2 is the arithmetic register index of the first operand.<br/>
The 16-bit immediate is the second operand.

### SHR, SAR
<img src="imgs/instruction_encodings_cat2a.svg" />

<br/>
Reg 1 is the arithmetic register index where the result will be saved to.<br/>
Reg 2 is the arithmetic register index of the register to right shift.<br/>
The 5-bit immediate is the number of bits to shift the register value to the right.

### MOV-RR
<img src="imgs/instruction_encodings_cat4.svg" />

<br/>
Reg 1 is the register index where the value will be copied.
Reg 2 is the register index whose value will be copied.

### MOV-R32
<img src="imgs/instruction_encodings_cat5.svg" />

<br/>
Reg 1 is the register index where the value will be loaded.
The instruction is followed by a 32-bit immediate.

### LOAD, STORE
<img src="imgs/instruction_encodings_cat6.svg" />

<br/>
Reg 1 is the arithmetic register to which data from memory will be loaded or
whose value will be saved to memory.<br/>
Reg 2 is the arithmetic register which can be left shifted.<br/>
Reg 3 is the other arithmetic register which can be added in specific addressing modes.<br/>
The "shift left" field is a 2-bit number, determining by how many bits the value
of Reg 2 is left shifted.<br/>
The "addressing mode" field contains one of the following numbers, which determine
the addressing mode:

- 0x0 &rarr; imm32
- 0x1 &rarr; R2 * x; where x = 1, 2, 4 or 8
- 0x2 &rarr; imm32 + R2 * x; where x = 1, 2, 4 or 8
- 0x3 &rarr; R2 * x + R3; where x = 1, 2, 4 or 8
- 0x4 &rarr; imm32 + R2 * x + R3; where x = 1, 2, 4 or 8

### PUSH-R
<img src="imgs/instruction_encodings_cat7.svg" />

<br/>
Reg 1 is the arithmetic register which will be pushed onto the stack.

### PUSH-32
<img src="imgs/instruction_encodings_cat0.svg" />

<br/>
The instruction is followed by a 32-bit immediate which will be pushed onto the stack.

### POP
<img src="imgs/instruction_encodings_cat7a.svg" />

<br/>
Reg 1 is the arithmetic register into which data will be popped.<br/>
The bit "use register" determines if the data is popped or just the stack pointer increased.

### JMP
<img src="imgs/instruction_encodings_cat8.svg" />

<br/>
When the "relative jump" bit is set, the processor will perform a relative jump
using the "jump offset" instead of a 32-bit immediate. If the bit is not set,
this instruction is followed by a 32-bit immediate.<br/>
The "call" and "return" bits enable the respective jump mode. Only one or none
of them may be set.<br/>
The "condition" field specify one of the following jump conditions:

- 0x00 &rarr; unconditional jump
- 0x01 &rarr; the Carry flag is set
- 0x02 &rarr; the Carry flag is not set
- 0x03 &rarr; the Overflow flag is set
- 0x04 &rarr; the Overflow flag is not set
- 0x05 &rarr; the Sign flag is set
- 0x06 &rarr; the Sign flag is not set
- 0x07 &rarr; the Zero flag is set (also means the compared numbers are equal)
- 0x08 &rarr; the Zero flag is not set (also means the compared numbers are unequal)
- 0x09 &rarr; the compared (signed) number is greater than the other
- 0x0A &rarr; the compared (signed) number is greater or equal to the other
- 0x0B &rarr; the compared (signed) number is lower than the other
- 0x0C &rarr; the compared (signed) number is lower or equal to the other
- 0x0D &rarr; the compared (unsigned) number is above the other
- 0x0E &rarr; the compared (unsigned) number is above or equal to the other
- 0x0F &rarr; the compared (unsigned) number is below the other
- 0x10 &rarr; the compared (unsigned) number is below or equal to the other

### INT
<img src="imgs/instruction_encodings_cat9.svg" />

<br/>
The "interrupt vector" field contains the interrupt vector with which the processor
will be interrupted.

### IN, OUT
<img src="imgs/instruction_encodings_cat10.svg" />

<br/>
The "port" is the port number on the port IO from which will be read/to which
will be written.<br/>
Reg 1 is the arithmetic register into which data will be saved or whose value
will be written out.
