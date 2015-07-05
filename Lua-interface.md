Lua standard library
--------------------

Lua standard library is supported (mostly).


Module `sys`
------------

This module is a bunch of native utilities that may be called from Lua code.

* `sys.printmem(addr [,len])` - prints hexadecimal and ASCII representation of `len` bytes (0x100 by default) starting from `addr` in kernel virtual memory. Does not return anything.

* `sys.memb(addr)` - returns a byte (a number in range 0..255) at `addr`. `sys.memb(addr, val)` - sets byte at `addr` to `val`.

* `sys.inb(port)` - reads a byte from hardware port `port`. Returns a number in range 0..255.
* `sys.outb(port, val)` - writes a byte `val` to a port `port`. Does not return anything.

* `sys.malloc(len)` - allocates `len` bytes in the kernel heap. Returns the pointer as a number.
* `sys.free(ptr)` - releases the pointer `ptr` from the kernel heap.

* `sys.symaddr(kernsym)` - if the kernel has its symbols loaded by GRUB into memory (it means it was booted not through qemu's option `-kernel`), looks up a symbol with name `kernsym` and returns its address.

* `sys.ccall(funptr [,arg1 [,arg2 [,arg3]]])` - uses `funptr` number (possibly gotten with `sys.symaddr`) as a pointer to a C function and calls it with the specified arguments; arguments may be: numbers, `nil`, strings, booleans. Consult with the source code to set arguments for a native function right. Returns the result of the native callee as a number.

Example of `sys` usage
----------------------

To execute an arbitrary kernel shell command, do:

```
lua> kshdo = sys.symaddr('kshell_do')
lua> sys.ccall(kshdo, 'heap info')
...
```

