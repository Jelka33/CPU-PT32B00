# PT32B00 CPU Architecture

# Interrupts

Interrupts are used to interrupt the processor in it's code execution to do some
other important things, like service a hardware interrupt, or to give over
the execution from a user process to the kernel of an operating system.

The PT32B00 architecture supports up to 64 different interrupts, some of which have
special meanings.

When an interrupt occurs, the processor will finish executing the current instruction
and check in CR0 register if interrupts are enabled and in ISRVR registers if
an interrupt service routine (ISR) for the occured interrupt is valid/present.
If both checks end positive, the processor will push the flags register and
the program counter to the stack and load the address of the ISR. If not,
the interrupt is ignored and the standard execution is continued. Upon finishing
servicing the interrupt the IRET instruction should be used to return to where
the processor left off.

## Interrupt Vector Table
The interrupt vector table (IVT) is a list where each 32-bit entry contains an
address pointing to an ISR. The entry index is the interrupt vector which
ISR should service. So e.g. if an interrupt with index 5 occurs, the ISR for
it will be the 5th entry in the IVT.

The address of the first entry is saved in the IVTAR register. ISRVR1 and ISRVR2
can be seen as a single 64-bit register (ISRVR1 being the lower and ISRVR2 the higher bits).
The index of the bit corresponds to the respective interrupt vector. If the bit
is set, the IVT entry for that interrupt vector is seen by the processor as valid/present.

Because there are 64 interrupts and each entry is 4 bytes long, the IVT takes up
64 * 4 bytes = 256 bytes.

This is the representation of how ISRVR1 and ISRVR2 indices work:

```
       ISRVRs (seen as a single 64-bit register)
| 63 62 61 60 ... 34 33 32   31 30 29 ... 03 02 01 00 |
| 31 30 29 28 ... 02 01 00 | 31 30 29 ... 03 02 01 00 |
          ISRVR2                      ISRVR1
```

## List of interrupts
| Interrupt Vector | Meaning |
|-----------------:|:--------|
|0x00|Invalid Instruction|
|0x01|Privilege Fault; occures when a kernel mode instruction is executed in user mode|
|0x02|Page Fault|
|0x03|Debug (single stap trap)|
|0x04|Breakpoint; triggered by breakpoints set in DR registers|
|0x05|Hardware interrupt|
|0x06|Hardware interrupt|
|0x07|Hardware interrupt|
|0x08|Hardware interrupt|
|0x09|Hardware interrupt|
|0x0A|Hardware interrupt|
|0x0B|Hardware interrupt|
|0x0C|Hardware interrupt|
|0x0D - 0x3F|User defined|
