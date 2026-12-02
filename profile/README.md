# core7

An experimental x86_64 Unix-like system combining the Linux kernel with an
OpenBSD-derived userland, built against musl libc and LLVM/Clang.

## Stack

- **Kernel:** Linux 6.6 LTS
- **C library:** musl (static-first, no glibc)
- **Toolchain:** Clang, LLD, LLVM binutils (no GNU target runtime)
- **Userland:** OpenBSD `bin`/`usr.bin`, plus Linux-native `sbin` tools
- **Packages:** custom package manager written from scratch

## Principles

- Keep the base system small enough for one person to read and maintain.
- Statically linked userland binaries by default.
- Avoid GNU components in the target system.
- No magic abstractions: plain Makefiles, shell scripts, and C.

## License

BSD 2-Clause unless noted otherwise by upstream sources.
