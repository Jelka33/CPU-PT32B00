# PT32B00 CPU Architecture

# Registers

There are in total 29 registers which are divided in arithmetic and special registers.
There is additionally the program counter register which can only be manipulated
through specific instructions. The program counter register contains the address
of the <i>following</i> instruction. This means the address of the current instruction
plus 4 or 8 bytes, depending on the instruction.

## Arithmetic Registers

Arithmetic registers are all the registers on which arithmetic and logic
operations can be performed directly. You can also directly use these in
LOAD, STORE, PUSH, POP, IN and OUT instructions. In this category are
15 general purpose registers and the stack pointer.

## Special Registers

Special registers can only be accessed through a MOV instruction or are
managed by the CPU core itself. These registers are used to store the CPU state
and to instruct the processor how it should work.
Here are all the special registers and their role:

* <b>Flags Register (FLAGS)</b> - contains ALU flags and some CPU state values
    * Bit 0 - Zero flag - the last arithmetic or logical operation resulted in a zero
    * Bit 1 - Carry flag - there was an unsigned overflow after the last arithmetic or logical operation
    * Bit 2 - Overflow flag - there was a signed overflow after the last arithmetic or logical operation
    * Bit 3 - Sign flag - the most significant bit of the last result was 1
    * Bit 4 - Privilege Mode - if the processor is in user mode this bit is 0, if in kernel mode then 1

* <b>Control Register 0 (CR0)</b> - used for controlling what the processor should do
    * Bit 0 - Enable Interrupts - if the bit is set, the processor will
    service occuring interrupts, otherwise ignore them
    * Bit 1 - Single Step Trap - when the bit is set, the processor will
    interrupt after each instruction (used for step wise debugging)
    * Bit 2 - Enable Paging - when the bit is set, the processor will perform
    the translation of virtual addresses into physical

* <b>Control Register 1 (CR1)</b> - contains the address of the page directory
of the current proces ([Paging](Virtual_Memory.md))

* <b>Control Register 2 (CR2)</b> - after a Page Fault Exception it contains the address
that was tried to be accessed

* <b>Control Register 3 (CR3)</b> - Page Fault Exception flags; it makes it clear what caused the exception
    * Bit 0 - set when the accessed page is present
    * Bit 1 - set when a write was performed to a read-only page
    * Bit 2 - set when a process tried to execute a non-executable page
    * Bit 3 - set when a process accessed a kernel only page in user mode

* <b>Interrupt Vector Table Address Register (IVTAR)</b> - contains the starting address
of the interrupt vector table

* <b>Interrupt Service Routine Validity Register 1 (ISRVR1)</b> - each bit corresponds
to an interrupt; if the bit is set, the interrupt service routine with the
respective index is present and can be executed

* <b>Interrupt Service Routine Validity Register 2 (ISRVR2)</b> - each bit corresponds
to an interrupt; if the bit is set, the interrupt service routine with the
respective index (+32) is present and can be executed

* <b>Debug Register 0 (DR0)</b> - used for enabling and processing breakpoints
    * Bit 0 - enable debug register 1
    * Bit 1 - enable debug register 2
    * Bit 2 - enable debug register 3
    * Bit 3 - enable debug register 4
    * Bits 4-5 - index of the breakpoint that occured (based on the debug registers 1-4)

* <b>Debug Register 1-4 (DR1 - DR4)</b> - each register holds an address that triggers
a debug interrupt if the respective register is enabled in DR0
