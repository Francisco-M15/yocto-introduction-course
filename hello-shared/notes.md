# HW01 — Cross-compiled app + shared library

## Toolchain

- Bootlin `aarch64--glibc--stable-2026.08-1` (GCC 15.3.0, glibc)
- Prefix: `aarch64-linux-` (not the `aarch64-linux-gnu-` used by distro cross compilers)
- Host: x86_64, Ubuntu 24.04 on WSL2
- Download URL and installation: step 0 of `commands.txt`

## Build commands

From the repository root:

```bash
cd hello-shared/
export PATH="$HOME/opt/toolchains/aarch64--glibc--stable-2026.08-1/bin:$PATH"
export CROSS_COMPILE=aarch64-linux-
make clean && make
```

`commands.txt` runs the whole sequence non-interactively (toolchain download, clean build,
verification): `cd hello-shared && bash commands.txt`. It regenerates `build.log` (build output)
and `verification.log` (`file` and `readelf` output).

## Runtime loader choice

I chose `$ORIGIN` over `LD_LIBRARY_PATH` because the search path travels inside the binary:
nothing has to be exported on the target before each run, and the setting does not leak into
other programs started from the same shell.

## Answers to the task questions

All `readelf` and `file` output below comes from `verification.log`.

**1. Which compiler option produces position-independent code, and why is it used for shared-library objects?**

`-fPIC`. From `build.log`, only the library object is compiled with it:

```text
aarch64-linux-gcc  -O2 -g -Wall -Wextra -Wpedantic -fPIC -c -o message.o message.c
```

A shared library can be loaded at a different address in every process, so its code must not
depend on a fixed address. PIC uses PC-relative addressing for its own code and data, and reaches
outside symbols through tables (GOT/PLT) that the loader fills in. The library's code is never
patched at load time, so one copy in memory is shared by every process that uses it.

When I tested without PIC, the host x86_64 linker refused to build the library
(`relocation R_X86_64_32 ... recompile with -fPIC`), while the AArch64 one linked this small file
anyway. That is luck of this file, not a reason to drop `-fPIC`.

**2. Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?**

The cross compiler runs on my x86_64 PC but produces AArch64 machine code (`file`: `ARM aarch64`),
which my PC's processor cannot execute. The kernel reads the ELF header and refuses it:

```text
$ ./hello
./hello: cannot execute binary file: Exec format error
```

Compiling only proves the code is valid for the target. To run it on the host, the same sources
have to be built again with the host compiler (`make clean && make CROSS_COMPILE=`), which
produces a different binary, as for a host unit test.

**3. Which `NEEDED` entry in `hello` records its dependency on the library?**

```text
 0x0000000000000001 (NEEDED)             Shared library: [libmessage.so]
```

The value is the library's `SONAME` (`-Wl,-soname,libmessage.so`). The `-L.` used at build time
is not stored in `hello`.

**4. Where is `print_message` undefined, and where is it defined?**

Undefined (`UND`) in `hello`; defined in `libmessage.so`, with a real address in section 11
(`.text`), 12 bytes long:

```text
hello:          6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND print_message
libmessage.so:  8: 00000000000005e0    12 FUNC    GLOBAL DEFAULT   11 print_message
```

**5. Which library supplies the C output routine used by `message.c`?**

`message.c` calls `printf`, but at `-O2` GCC turns a `printf` of a constant string ending in `\n`
into `puts`. `libmessage.so` imports `puts` and lists `libc.so.6` as its only `NEEDED` entry, so the
GNU C library supplies it:

```text
libmessage.so:  6: 0000000000000000     0 FUNC    GLOBAL DEFAULT  UND puts@GLIBC_2.17 (2)
libmessage.so:  0x0000000000000001 (NEEDED)             Shared library: [libc.so.6]
```

**6. How will the runtime dynamic loader find `libmessage.so` after both files are copied to another machine?**

```text
      [Requesting program interpreter: /lib/ld-linux-aarch64.so.1]
 0x000000000000000f (RPATH)              Library rpath: [$ORIGIN]
```

The kernel starts the interpreter recorded in `hello`. The loader reads the `NEEDED` entries,
expands `$ORIGIN` to the directory that contains `hello` and finds `libmessage.so` there;
`libc.so.6` comes from the target's default library directories. It works whenever both files
are in the same directory (see "Runtime loader choice").

## Problems found and how I solved them

- **`};` after function bodies:** with `-Wpedantic`, GCC warned
  `ISO C does not allow extra ';' outside of a function`. Removed the stray `;`.
- **Toolchain prefix:** `task.md` uses `aarch64-linux-gnu-`, but Bootlin's tools are named
  `aarch64-linux-gcc`, `aarch64-linux-readelf`, and so on. Set `CROSS_COMPILE=aarch64-linux-`.
- **Truncated symbol names:** `readelf --dyn-syms` cuts names at 80 columns
  (`_[...]@GLIBC_2.34`). Added `-W` to see `__libc_start_main@GLIBC_2.34`, which sets the minimum
  glibc version on the target.

## Optional: run on target

Requirements for the target, from the ELF files:

- AArch64 CPU with a 64-bit userspace and the loader at `/lib/ld-linux-aarch64.so.1`
- glibc 2.34 or newer (`__libc_start_main@GLIBC_2.34`).

The commands are in the optional section at the end of `commands.txt`.
