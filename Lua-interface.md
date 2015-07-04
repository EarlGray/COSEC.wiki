Lua standard library
--------------------

Lua standard library is supported (mostly).


Module `sys`
------------

This module is a bunch of native utilities that may be called from Lua code.

* `sys.heapinfo()` – prints essential information about the kernel heap into tty and writes detailed information about each heap chunk to the kernel log (usually COM1). Does not return anything.

* `sys.mem(addr [,len])` - prints hexadecimal and ASCII representation of `len` bytes (0x100 by default) starting from `addr` in kernel virtual memory. Does not return anything.

* `sys.inb(port)` - reads a byte from hardware port `port`. Returns a number in range 0..255.
* `sys.outb(port, val)` - writes a byte `val` to a port `port`. Does not return anything.

* `sys.symaddr(kernsym)` - if the kernel has its symbols loaded by GRUB into memory (it means it was booted not through qemu's option `-kernel`), looks up a symbol with name `kernsym` and returns its address.

* `sys.ccall(funptr [,arg1 [,arg2 [,arg3]]])` - uses `funptr` number (possibly gotten with `sys.symaddr`) as a pointer to a C function and calls it with the specified arguments; arguments may be: numbers, `nil`, strings, booleans. Consult with the source code to set arguments for a native function right. Returns the result of the native callee as a number.

