Lua standard library
====================

Lua standard library is supported (mostly).

Module `sys`
============

`sys.heapinfo()`  - prints essential information about the kernel heap into tty and writes detailed information about each heap chunk to the kernel log (usually COM1).

`sys.mem(addr [, len])` - prints hexadecimal and ASCII representation of `len` bytes (0x100 by default) starting from `addr` in kernel virtual memory.

`sys.inb(port)` - reads a byte from hardware port `port`.
`sys.outb(port, val)` - writes a byte `val` to a port `port`.

`sys.symaddr(kernsym)` - if the kernel has its symbols loaded by GRUB into memory (it means it was booted not through qemu's option `-kernel`), look up a symbol with name `kernsym` and returns its address.

`sys.ccall(funptr [,arg1 [,arg2 [,arg3]]])` - uses `funptr` number as a pointer to a C function and calls it with the specified arguments; arguments may be: numbers, `nil`, strings, booleans. Consult with the source code to set arguments for a native function right.

