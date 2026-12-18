# notes.md — Cross-compiled C application and shared library (AArch64)

## 1. Overview

```text
hello-shared/
├── Makefile
├── main.c        # includes message.h, calls print_message() once, returns EXIT_SUCCESS
├── message.c     # print_message(): puts("Hello from a shared library!");
├── message.h     # declares void print_message(void);
└── notes.md
```

`main.c` does not print anything itself. `message.c` is compiled only into
`libmessage.so`, and `hello` is linked against that library by name
(`-L. -lmessage`), so `print_message` is resolved at run time by the dynamic
loader rather than being copied into the executable.

`message.c` uses `puts()`, which writes the string plus one trailing newline to
stdout. The program therefore prints exactly `Hello from a shared library!\n`.

## 2. Toolchain used

| Item | Value |
|---|---|
| Host | x86_64 Linux, Bash, GNU make, `file` |
| Cross-toolchain | GNU AArch64 Linux toolchain, prefix `aarch64-linux-gnu-` (the course toolchain; on Debian/Ubuntu: packages `gcc-aarch64-linux-gnu` and `binutils-aarch64-linux-gnu`) |
| Compiler version | *first line of `aarch64-linux-gnu-gcc --version`; also recorded in `build.log`* |
| Target | AArch64 (ARM64) Linux, glibc userspace (e.g. 64-bit Raspberry Pi OS on a Raspberry Pi 4) |
| ELF tools | `aarch64-linux-gnu-readelf` (the toolchain's binutils) |

The prefix is selected through the `CROSS_COMPILE` make variable. The Makefile
defaults to `aarch64-linux-gnu-`. Either an environment variable or a command-line
override replaces it:

```bash
export CROSS_COMPILE=aarch64-linux-     # Bootlin toolchain
make CROSS_COMPILE=aarch64-linux-       # same, one-off
```

For a Bootlin toolchain that is not on `PATH`, add its `bin` directory first:
`export PATH=/path/to/bootlin-toolchain/bin:$PATH`.

## 3. Build

### Makefile design

| Target | Prerequisites | Recipe (key flags) |
|---|---|---|
| `all` (default) | `hello libmessage.so` | none |
| `message.o` | `message.c message.h` | `$(CC) $(CFLAGS) -fPIC -c` |
| `libmessage.so` | `message.o` | `$(CC) -shared -Wl,-soname,libmessage.so` |
| `main.o` | `main.c message.h` | `$(CC) $(CFLAGS) -c` |
| `hello` | `main.o libmessage.so` | `$(CC) -o hello main.o -L. -lmessage -Wl,--enable-new-dtags -Wl,-rpath,'$$ORIGIN'` |
| `clean` | none | `rm -f hello libmessage.so *.o` |

* `CC = $(CROSS_COMPILE)gcc`. No rule hardcodes the host `gcc`.
* Both objects list `message.h` as a prerequisite, so changing the header
  rebuilds both of them. Changing a `.c` file rebuilds only its own object and
  whatever is linked from it.
* `hello` depends on `libmessage.so`, so the library always exists before the
  executable is linked. This keeps `make -j` safe.
* No recipe is hidden with `@`, so every compiler and linker command is printed
  and ends up in `build.log`.

### Build command (produces `build.log`)

Run from the project directory in Bash:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
# export PATH=/path/to/toolchain/bin:$PATH   # only if the toolchain is not on PATH

{
    printf 'CROSS_COMPILE=%s\n' "$CROSS_COMPILE"
    "${CROSS_COMPILE}gcc" --version &&
    make clean &&
    make
} 2>&1 | tee build.log
build_status=${PIPESTATUS[0]}
printf 'Build exit status: %d\n' "$build_status" | tee -a build.log
```

The compile and link commands that `make` prints (with `CROSS_COMPILE=aarch64-linux-gnu-`):

```text
rm -f hello libmessage.so *.o
aarch64-linux-gnu-gcc -Wall -Wextra -O2 -c -o main.o main.c
aarch64-linux-gnu-gcc -Wall -Wextra -O2 -fPIC -c -o message.o message.c
aarch64-linux-gnu-gcc  -shared -Wl,-soname,libmessage.so -o libmessage.so message.o
aarch64-linux-gnu-gcc  -o hello main.o -L. -lmessage \
    -Wl,--enable-new-dtags -Wl,-rpath,'$ORIGIN'
```

## 4. Runtime-loader choice: `$ORIGIN` in `DT_RUNPATH`

**Choice:** `hello` is linked with `-Wl,-rpath,'$ORIGIN'` and `--enable-new-dtags`.
This writes a `RUNPATH` entry whose value is the literal string `$ORIGIN`.

**How the library is found on another machine:**

1. The kernel starts the program interpreter named in `hello`'s `PT_INTERP`
   header, `/lib/ld-linux-aarch64.so.1` (see `readelf -l hello`).
2. The dynamic loader reads `hello`'s `NEEDED` entries: `libmessage.so` and `libc.so.6`.
3. For `libmessage.so` it searches, in order: `LD_LIBRARY_PATH`, then
   `DT_RUNPATH`, then `/etc/ld.so.cache`, then the default directories
   (`/lib`, `/usr/lib`, …).
4. In the `RUNPATH` entry it expands `$ORIGIN` to *the directory that contains
   `hello`*. So when both files are copied into the same directory, the
   loader finds `libmessage.so` there, from whatever directory the program is
   started.

**Why `$ORIGIN` rather than `LD_LIBRARY_PATH`:**

* The two files can be moved anywhere together and `./hello` works with no
  extra setup or wrapper script.
* No absolute host path (such as `/home/<me>/hello-shared`) is baked in; the
  `RUNPATH` holds only the relocatable token `$ORIGIN`.
* `LD_LIBRARY_PATH` still works as a manual override because it is searched before
  `RUNPATH`. For example, `LD_LIBRARY_PATH=/some/dir ./hello` would pick up a
  different build of the library for testing.

`--enable-new-dtags` is passed explicitly because GNU ld's default differs between
toolchain builds: some emit the older `RPATH` tag, others `RUNPATH`. Making it
explicit keeps the `readelf` output identical across the course toolchain and
Bootlin. `RUNPATH` is the modern tag; unlike `RPATH`, `LD_LIBRARY_PATH` can
override it.

**Build-time vs run-time:** `-L. -lmessage` tells the *static linker*, at build
time, where to find `libmessage.so` so it can check the symbols and record the
`NEEDED` entry. That information is not used at run time. The
`RUNPATH`/`$ORIGIN` entry is what the *runtime dynamic loader* uses on the target.

## 5. Inspecting the dynamic linkage (host side)

Run with the cross-toolchain's `readelf`. The values shown below are the AArch64
results to expect; section indices and addresses vary by toolchain.

### Architecture

```bash
file hello libmessage.so
```

Expected:
`hello: ELF 64-bit LSB pie executable, ARM aarch64, version 1 (SYSV), dynamically linked, interpreter /lib/ld-linux-aarch64.so.1, for GNU/Linux 3.7.0, with debug_info, not stripped`
and `lbmessage.so: ELF 64-bit LSB shared object, ARM aarch64, version 1 (SYSV), dynamically linked, with debug_info, not stripped`.
Some toolchains are built without default PIE; their `file` output says
`executable` instead of `pie executable`. Both are ARM64 executables.

### Which `NEEDED` entry records the dependency?

```bash
readelf -d hello
```

```text
 (NEEDED)   Shared library: [libmessage.so]   <- dependency on our library
 (NEEDED)   Shared library: [libc.so.6]
 (RUNPATH)  Library runpath: [$ORIGIN]
```

The string `libmessage.so` comes from the library's `SONAME`, which is set with
`-Wl,-soname,libmessage.so`. `readelf -d libmessage.so` shows
`(SONAME) Library soname: [libmessage.so]`.

### Where is `print_message` undefined, and where is it defined?

```bash
readelf --dyn-syms -W hello         | grep print_message # UND
readelf --dyn-syms -W libmessage.so | grep print_message # defined
```

* In `hello`: `FUNC GLOBAL DEFAULT UND print_message`. `UND` means
  undefined, so the executable only references it.
* In `libmessage.so`: `FUNC GLOBAL DEFAULT <n> print_message` with a non-zero
  value and size. It is defined in a real section (`.text`, index `<n>`).

### Which library supplies the C output routine?

```bash
readelf -d libmessage.so            | grep NEEDED
readelf --dyn-syms -W libmessage.so | grep puts
```

* `libmessage.so` has `(NEEDED) Shared library: [libc.so.6]`.
* `puts` is `UND puts@GLIBC_2.17` in `libmessage.so`. 2.17 is the glibc symbol
  version of the AArch64 port.

So `puts` is supplied by the C library, glibc's `libc.so.6`, at run time. If a
Bootlin musl or uClibc toolchain is used instead, the `NEEDED` entry names that
libc (for example `libc.so`) and the symbol has no `GLIBC_` version. The target
must then run the same C library.

### Runtime search path and program interpreter

```bash
readelf -d hello | grep -E 'RUNPATH|RPATH'
0x000000000000001d (RUNPATH)            Library runpath: [$ORIGIN]

readelf -l hello | grep interpreter
[Requesting program interpreter: /lib/ld-linux-aarch64.so.1]

```

Expected: `Library runpath: [$ORIGIN]` and
`[Requesting program interpreter: /lib/ld-linux-aarch64.so.1]`.

Optional extra check: `aarch64-linux-gnu-readelf -d libmessage.so | grep TEXTREL`
prints nothing. A shared object built from PIC code needs no text relocations.

## 6. Answers to the questions in the task

### ❓ Which compiler option produces position-independent code, and why is it used for shared-library objects?

**`-fPIC`** (the related `-fpic` may produce smaller code, but on some
architectures it limits the size of the Global Offset Table. `-fPIC` has no such
limit, so it is the safe choice.)

A shared library is not linked to a fixed address. The dynamic loader `mmap`s it
wherever there is room, and the address differs between processes and between
runs because of ASLR. Position-independent code works at any load address:

* code and local data are reached with PC-relative addressing (on AArch64,
  `adrp`/`add`);
* global data and functions that may live in another module are reached
  indirectly through the **GOT** (Global Offset Table) and **PLT**. The loader
  fills these in at load time.

Only the small, writable GOT is patched by the loader, so the library's `.text`
section never has to be modified. It can stay read-only and its physical pages
can be **shared between every process** that uses the library. That sharing is the
main point of a shared library. Without `-fPIC`, the linker either refuses to build
the `.so` (relocation errors that end in "recompile with -fPIC") or has to emit
text relocations. Those make the code pages writable and unshared, and hardened
systems reject them. Toolchains that build position-independent executables by
default sometimes hide this problem. The Makefile still passes `-fPIC` explicitly
so the result does not depend on how the compiler was configured.

### ❓ Why does successfully compiling on your Linux PC not imply that the resulting program can run on that PC?

Compiling is translation, not execution. The cross-compiler is an x86_64 program
that runs on the PC, but the code it *emits* is AArch64 machine code: a different
instruction set, register set and calling convention, in an ELF file whose header
says `e_machine = AArch64`. The x86_64 CPU cannot decode those instructions, and
the kernel refuses to load the file, so running `./hello` on the PC fails with
`cannot execute binary file: Exec format error`. Even apart from the CPU, the
binary asks for the AArch64 dynamic loader `/lib/ld-linux-aarch64.so.1` and an
AArch64 `libc.so.6`, and the host does not provide them. It would only run through
an emulator such as QEMU user-mode via `binfmt_misc`, and this assignment
deliberately does not use one. The binary is built for the build *target*, which
is not the *host*.

## 7. Problems solved

1. **`CC ?= …` would be ignored.** GNU make predefines `CC = cc`, so a
   conditional assignment never takes effect and the host compiler would be used.
   The Makefile uses a plain assignment `CC = $(CROSS_COMPILE)gcc`. Only
   `CROSS_COMPILE` uses `?=`, so it can come from the environment or the command line.
2. **Getting a literal `$ORIGIN` into the binary.** `$ORIGIN` passes through two
   expansions. Make turns `$O…` into a (usually empty) make variable, so the
   Makefile writes `$$ORIGIN`. The shell would then expand `$ORIGIN` as a shell
   variable, so it is wrapped in single quotes: `-Wl,-rpath,'$$ORIGIN'`.
   `readelf -d hello` confirms that the stored value is exactly `[$ORIGIN]`.
3. **`RPATH` vs `RUNPATH` differing between toolchains.** Fixed with an explicit
   `-Wl,--enable-new-dtags` (see section 4).
4. **Linking against the library rather than its source.** `message.c` appears only
   in the `message.o` → `libmessage.so` rules. `hello` is linked from `main.o`
   with `-L. -lmessage`, and the `UND print_message` entry in `hello` proves
   it.
5. **Stale objects after switching toolchains.** Object files do not record which
   compiler built them. After a host build, a later `make` with a cross prefix
   would consider `main.o`/`message.o` up to date and try to link x86_64 objects
   with the AArch64 linker. The build log procedure always runs `make clean`
   first, and `make clean` should be run whenever `CROSS_COMPILE` changes.
6. **Header changes not triggering rebuilds.** `message.h` is listed as a
   prerequisite of both `main.o` and `message.o`.

<!-- Add any further problems you hit in your own environment here. -->

## 8. Reproduction and verification commands (for the automated verifier)

Prerequisite (not run by the verifier): the AArch64 toolchain is installed, e.g.
`sudo apt-get install gcc-aarch64-linux-gnu binutils-aarch64-linux-gnu make file`
on Debian/Ubuntu.

Ordered, non-interactive, run from the project directory in Bash:

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
# export PATH=/path/to/toolchain/bin:$PATH     # only if the toolchain is not on PATH
"${CROSS_COMPILE}gcc" --version
make clean
make
file hello libmessage.so
"${CROSS_COMPILE}readelf" -h hello libmessage.so | grep -E 'File:|Type:|Machine:'
"${CROSS_COMPILE}readelf" -d hello
"${CROSS_COMPILE}readelf" -d libmessage.so
"${CROSS_COMPILE}readelf" --dyn-syms -W hello
"${CROSS_COMPILE}readelf" --dyn-syms -W libmessage.so
"${CROSS_COMPILE}readelf" -l hello | grep interpreter
```

What each step must show:

| Command | Must show |
|---|---|
| `make` | creates `hello` and `libmessage.so`, exit status 0 |
| `file …` | both files `ARM aarch64`; `hello` an executable, `libmessage.so` a shared object |
| `readelf -d hello` | `NEEDED [libmessage.so]`, `NEEDED [libc.so.6]`, `RUNPATH [$ORIGIN]` |
| `readelf -d libmessage.so` | `SONAME [libmessage.so]`, `NEEDED [libc.so.6]` |
| `--dyn-syms hello` | `UND print_message` |
| `--dyn-syms libmessage.so` | `print_message` defined (section index, non-zero size); `UND puts@GLIBC_2.17` |
| `readelf -l hello` | interpreter `/lib/ld-linux-aarch64.so.1` |
