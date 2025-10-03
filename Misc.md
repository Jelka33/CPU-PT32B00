# PT32B00 CPU Architecture

# Miscellaneous

## Power-up
Upon being started the CPU should execute the instruction at the address
`0xFFFF'FFF8`. There are 8 bytes after this address allowing for an absolute jump.
The idea behind this is to memory-map the ROM at the top of the address space and
the instruction at that address should be preferrably a jump to the beginning of
the ROM code.

## Kernel-mode-only instructions
These are the instructions that can't be executed in user-mode processes. Doing so
would cause a Privilege Fault. They include:
- <b>MOV</b> to and from CR, IVTAR, ISRVR and DR registers
- <b>IRET</b>
- <b>IN</b>
- <b>OUT</b>
- <b>CLI</b>
- <b>STI</b>

## Peripherals
The architecture is not strictly concerned of the peripherals that may come with
a processor implementation or a system. Specific data on their usage and access
to them is provided by the developer. Some expected peripherals are: a memory
management unit, a translation lookaside buffer (TLB) for virtual memory and a cache.

Peripherals can be accessed as port-mapped IO or as memory-mapped IO, depending
on developers decision.
