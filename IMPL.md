# persist-os implementation log

Experimental OS with orthogonal persistence as its core thesis.
Every entry documents what exists, why it exists, and what comes next.

---

## current status

Step 1 complete — bare kernel boots and prints to serial output.
Steps 2+ (persistent memory region, heap, checkpoint) not yet implemented.

---

## project structure

```
persist-os/
├── .cargo/config.toml      cargo build configuration
├── rust-toolchain.toml     pins to nightly toolchain
├── Cargo.toml              dependencies and build metadata
├── IMPL.md                 this file
└── src/
    ├── main.rs             kernel entry point
    └── serial.rs           serial port output (our println)
```

---

## config files

### `rust-toolchain.toml`
Pins the project to nightly Rust.
- `channel = "nightly"` — required for `build-std` (recompiling core/alloc for our target)
- `rust-src` — source for core/alloc so cargo can recompile them
- `llvm-tools-preview` — needed by bootimage to create bootable disk images

### `.cargo/config.toml`
- `build-std` — recompiles `core`, `compiler_builtins`, `alloc` for our bare-metal target instead of using precompiled versions (which assume a real OS)
- `build-std-features = ["compiler-builtins-mem"]` — includes memcpy/memset implementations (no libc available)
- `target = "x86_64-unknown-none"` — built-in bare-metal x86_64 target, no OS assumed
- `runner = "bootimage runner"` — `cargo run` boots the kernel in QEMU via bootimage

### `Cargo.toml`

| dependency | purpose |
|---|---|
| `bootloader 0.9` | creates a bootable image, maps physical memory, jumps to our kernel |
| `bootloader/map_physical_memory` | feature that gives us a virtual address offset to all physical memory |
| `volatile` | prevents compiler from optimizing away hardware register reads/writes |
| `spin` | spinlock mutex — no OS means no blocking locks |
| `x86_64` | safe wrappers for x86_64 instructions (hlt, port I/O, page tables, etc.) |
| `uart_16550` | driver for the 16550 UART serial chip |
| `pic8259` | driver for the 8259 PIC interrupt controller (hardware interrupts) |
| `lazy_static` | lets us declare statics that need runtime initialization |
| `lazy_static/spin_no_std` | uses spinlock instead of std mutex (no OS) |

`panic = "abort"` — on panic, halt immediately. No stack unwinding (unwinding requires OS support).

`[package.metadata.bootimage]` — QEMU args used when running tests:
- `isa-debug-exit` — lets the kernel signal pass/fail to QEMU by writing to port 0xf4
- `serial stdio` — pipes serial output to the terminal so we can read test results
- `display none` — headless (no window) for test runs
- `test-success-exit-code = 33` — QEMU exit code that means "tests passed"

---

## `src/serial.rs`

Serial port = a simple way to get text out of the kernel during development.
We write to the UART chip and QEMU pipes it to stdout.

### `SERIAL1: Mutex<SerialPort>`
Global serial port instance, protected by a spinlock.
- `SerialPort::new(0x3F8)` — 0x3F8 is the standard I/O port address for COM1
- `lazy_static!` — initialized on first use (statics can't call functions at compile time in no_std)
- `Mutex` — prevents two parts of the kernel writing at the same time and garbling output

### `_print(args)`
Internal print function. Takes a `fmt::Arguments` value (what `format_args!` produces) and writes it to the serial port. Prefixed with `_` and `#[doc(hidden)]` because it's an implementation detail — call the macros instead.

### `serial_print!` macro
Thin wrapper around `_print`. Constructs a `fmt::Arguments` from a format string and calls `_print`.

### `serial_println!` macro
Same as `serial_print!` but appends `\n`. Three arms:
- `serial_println!()` — just a newline
- `serial_println!("text")` — text + newline
- `serial_println!("fmt {}", val)` — formatted text + newline

---

## `src/main.rs`

### attributes
- `#![no_std]` — don't link the standard library (it needs an OS)
- `#![no_main]` — don't use the normal Rust entry point (no runtime to call `main`)
- `#![feature(abi_x86_interrupt)]` — enables the `x86-interrupt` calling convention for interrupt handlers (not yet used, added for when we implement interrupts)

### `entry_point!(kernel_main)`
Macro from the `bootloader` crate. Registers `kernel_main` as the kernel entry point with the correct signature. The bootloader jumps here after setting up the CPU and mapping memory.

### `kernel_main(_boot_info: &'static BootInfo) -> !`
The kernel entry point. `-> !` means it never returns — there's nothing to return to.
`BootInfo` is passed by the bootloader and contains:
- physical memory map (what RAM exists and where)
- physical memory offset (how to translate physical → virtual addresses)

Currently just prints to serial and halts. `_boot_info` is prefixed with `_` because we receive it but don't use it yet — we will when we set up the persistent memory region.

`x86_64::instructions::hlt()` — executes the HLT instruction. Pauses the CPU until the next interrupt. Better than a busy spin loop, saves power.

### `panic(info: &PanicInfo) -> !`
Called by the Rust runtime on any panic (failed assert, unwrap on None, etc.).
Prints the panic info to serial so we can read it, then halts.
`#[panic_handler]` — required in no_std. Without this, the compiler refuses to build.

---

## planned modules (not yet implemented)

| module | purpose |
|---|---|
| `src/vga.rs` | VGA text mode output (80x25 terminal on screen) |
| `src/persist.rs` | persistent memory region — the core of this OS |
| `src/heap.rs` | heap allocator backed by the persistent region |
| `src/checkpoint.rs` | write-ahead log for crash-safe persistence |

---

## roadmap

- [x] Step 0 — repo setup, toolchain, target
- [x] Step 1 — bare kernel boots, serial output works
- [ ] Step 2 — persistent memory region (fixed physical region treated as non-volatile)
- [ ] Step 3 — persistent heap allocator (bump allocator over the persistent region)
- [ ] Step 4 — checkpoint / WAL (crash safety)
- [ ] Step 5 — persistence API (what programs actually call)
