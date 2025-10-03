# PT32B00 CPU Architecture

## A small 32-bit architecture

PT32B00 is a small architecture for an application processor. It supports standard
arithmetic and logic operations as well as some more advanced concepts like
virtual memory for support of operating systems. This is built as a hobby project
so expect it to have some holes and not be as professional as the real architectures.

This repository serves as a documentation. For the implementation of this
architecture in hardware take a look at
[CPU-PT32B00-Hardware repository](https://github.com/Jelka33/CPU-PT32B00-Hardware).

## Key features

* 32-bit
* little-endian
* 15 general purpose registers
* virtual memory support
* conditional calls and returns

## Usage

You can freely extend and change the architecture as well as make your own
implementations of it. I'd like to see what others can come up with.

If you are extending and building on top of PT32B00, eventually keep the name
recognizable, but add your own designation : \) .

## Docs Contents

- [Registers](Registers.md)
- [Instructions](Instructions.md)
- [Interrupts](Interrupts.md)
- [Virtual Memory](Virtual_Memory.md)
- [Miscellaneous](Misc.md)
