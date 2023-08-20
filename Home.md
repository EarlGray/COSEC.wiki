Welcome to the COSEC wiki!

COSEC is a half-finished BSD-like kernel for x86. It also has a built-in kernel-mode [Lua shell](https://github.com/EarlGray/COSEC/wiki/Lua-interface).

Implemented at the moment:
- a subset of libc, kernel heap;
- a few simple drivers: PS/2 keyboard, serial ports, reading CMOS clock, probing PCI bus, timers;
- built-in kernel shell for debugging;
- unix-like virtual file system with the following implementation: ramfs (uses blocks from the heap);
- unix-like filesystem "devices": /dev/kmsg, /dev/tty*;
- a simple demo of multithreading;
- parsing ELF files; kernel symbols introspection; parsing an `init` executable;
- a virtio-net driver and a network stack with rudimentory support for IPv4, UDP, DHCP and ICMP pings. 

Userspace processes are being worked on:
- there are system calls;
- `libc` is abstracted out and may be used in kernel as well as in the userspace;
- there is support for `init` executable parsing;
