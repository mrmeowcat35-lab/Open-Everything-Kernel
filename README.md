# Open Everything Kernel (OEK)

The **Open Everything Kernel (OEK)** is an experimental operating system architecture that eliminates the boundary between passive data files and executable code. Instead of relying on external applications to open documents, images, or directories, **every object in OEK is a self-executing app bundle (`.ext.exe`)** carrying its own logic, interface, and system permissions.

---

## 🏛️ Core Architectural Pillars

* **Self-Executing Objects (`*.ext.exe`):** Files carry their own UI layout, metadata, and runtime pointers (`photo.png.exe`, `document.pdf.exe`). Double-clicking a file executes its internal launcher rather than querying an external program.
* **Active Workspace Folders (`*.folder.exe`):** Directories function as modular apps. A folder can execute its own build scripts, enforce sandboxed permissions, or render specialized workspace UI layouts for its contents.
* **Direct Hypervisor Booting:** ISO images and system binaries run as self-contained virtualized containers. Commands like `boot image.iso.exe` launch isolated OS instances without unpacking or mounting to disk.
* **Shared Engine Deduplication:** To prevent disk bloat, `.exe` wrappers use light kernel symlinks to point to global, cached micro-runtimes (WebAssembly/C++) stored in system RAM (`/sys/runtimes/`).
* **Universal Object Terminal:** The command line acts as a live object supervisor to inspect, stream, pause, or execute any file format instantly.

---

## 📂 System Architecture & File Structure

* /oek-root
* ├── /boot
* │   ├── boot.s               # Multiboot assembly entry point
* │   └── linker.ld            # Kernel memory map & linker script
* ├── /kernel
* │   ├── main.c               # Kernel entry point & hardware setup
* │   ├── ipc.c                # Inter-Process Communication & object supervisor
* │   ├── hypervisor.c         # Lightweight container & VM manager
* │   └── WASM_runtime.c       # Universal WebAssembly execution engine
* ├── /sys
* │   └── /runtimes            # Shared system engines (PNG, PDF, Audio, ISO)
* ├── /terminal
* │   └── shell.c              # Universal Object Terminal source
* └── README.md

---

## 🧰 Prerequisites & Toolchain

To compile and test the kernel, set up the following environment (Linux / WSL2):

* **Cross-Compiler:** `i686-elf-gcc` (or `x86_64-elf-gcc`)
* **Assembler:** `NASM` or `GNU Assembler (as)`
* **Linker:** `GNU ld`
* **Virtual Machine / Emulator:** `QEMU` (`qemu-system-i386` or `qemu-system-x86_64`)
* **Build Automation:** `make`

---

## ⚙️ Compilation & Boot Guide

### 1. Build the Bootloader & Core Kernel
Compile the assembly entry, core C modules, and link them into a multiboot binary:

# Assemble bootloader
i686-elf-as boot/boot.s -o build/boot.o

# Compile kernel sources
* i686-elf-gcc -c kernel/main.c -o build/main.o -std=gnu99 -ffreestanding -O2 -Wall
* i686-elf-gcc -c kernel/ipc.c -o build/ipc.o -std=gnu99 -ffreestanding -O2 -Wall
* i686-elf-gcc -c kernel/WASM_runtime.c -o build/WASM_runtime.o -std=gnu99 -ffreestanding -O2 -Wall

# Link binary
i686-elf-gcc -T boot/linker.ld -o build/oek-kernel.bin -ffreestanding -O2 -nostdlib build/*.o -lgcc

### 2. Boot in QEMU Virtual Machine
Run the compiled kernel image inside QEMU:

qemu-system-i386 -kernel build/oek-kernel.bin -m 512M

---

## 🖥️ Universal Object Terminal Command Reference

| Command | Syntax Example | Description |
| :--- | :--- | :--- |
| Execute | ./photo.png.exe | Launches the file's self-contained viewer or interface. |
| Inspect | inspect ./doc.pdf.exe | Displays embedded code, assets, exposed methods, and permissions. |
| Boot | boot ./system.iso.exe | Boots a disc image live inside a hypervisor app container. |
| Freeze | freeze ./app.exe | Suspends active execution state back to a dormant file on disk. |
| Pipe Stream | ./audio.mp3.exe --stream | ./vis.exe | Streams raw object data across independent app wrappers. |

---

## 📜 File Spec: Packaging Custom `.ext.exe` Objects

To package custom data into an OEK-compliant object wrapper:

1. **Manifest (`manifest.json`):** Defines permissions, entry points, and required runtime pointers.
2. **Payload (`data.bin`):** Contains raw asset data (JPEG, PDF, C++ source, or audio bytes).
3. **Symlink (`runtime.symlink`):** Points to `/sys/runtimes/<engine_name>.wasm`.

{
  "object_name": "sample_document",
  "version": "1.0",
  "data_type": "application/pdf",
  "required_runtime": "/sys/runtimes/pdf_engine.wasm",
  "permissions": ["display", "filesystem_read_local"]
}
