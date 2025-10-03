# PT32B00 CPU Architecture

# Virtual Memory

Virtual memory is a process where accessed memory addresses are bound to different
physical memory addresses. This allows multiple processes to use the same memory
addresses internally for their code or data but different in the physical memory.
It also ensures data safety and protects against code injection because it isolates
address spaces of different processes.

For more general information about virtual memory and paging, look it up on the
internet. This document only summarizes the specifics how it works in this
architecture.

## Virtual address layout
Each address is a 32-bit number. The 10 most significant bits represent the
page directory index, the following 10 bits the page table index and the 12 least
significant bits are the offset inside the page.

## Page directory
Page directory contains 1024 entries that lead to page tables. The address of the
first entry is held in the CR1 register and specific entries are accessed by adding
the page directory index onto this address.

Each entry is 32-bits long. Their layout is:
| Bits | Meaning |
|:----:|:--------|
|31-22| Page Table Address - the address of the first entry in the respective page table |
|21-1| unused |
|0| the page directory entry is present and valid |

## Page table
Page table contains 1024 entries that lead to pages. The address of the first
entry is obtained through a page directory. Then onto this address is added
the page table index to access a specific entry.

Each entry is 32-bits long. Their layout is:
| Bits | Meaning |
|:----:|:--------|
|31-22| Page Frame Address - the starting address of the respective page|
|21-5| unused|
|4| Global - the page table entry should not be flushed from the TLB upon a process switch|
|3| User Enable - if not set and a user process tries to access the page, a page fault will be raised|
|2| Execute Enable - when set, the data is treated as code/instructions|
|1| Write Enable - when not set, the page is read-only|
|0| Present - the page table entry is present and valid|

## Page
A page (or page frame) is a 4KiB continuous block of ram which can be mapped
through page directory and page tables to different virtual memory addresses.
The 12 least significant bits of a virtual address are the offset inside the page
and are unchanged used as the 12 least significant bits of the physical address,
whereas the other 20 bits are obtained through a page table and can be mapped
to multiple virtual addresses.

Every page directory and page table is exactly one page long and it is thus
recommended to put them at 4KiB aligned addresses. Additionally, some implementations
may assume that every page directory and table will be aligned that way and as such
won't work with misaligned addresses.
