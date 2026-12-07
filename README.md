# ARM M-Assembly

> The code provided as part of this repository is ONLY for learning purposes!

# Installation and Setup

This project uses ARM Cortex-M3 assembly, GNU ARM Embedded Toolchain, QEMU, GDB Multiarch and GDB Dashboard.

## 1. Install Required Packages (Ubuntu 24.04)

Update the package list:

```bash
sudo apt update
sudo apt upgrade -y
```

Install ARM GNU Toolchain and Binutils:

```bash
sudo apt install gcc-arm-none-eabi binutils-arm-none-eabi -y
```

Install QEMU:

```bash
sudo apt install qemu-system-arm -y
```

Install GDB Multiarch:

```bash
sudo apt install gdb-multiarch -y
```

Install Make and other utilities:

```bash
sudo apt install make wget python3-pygments -y
```

## 2. Verify Installation

```bash
arm-none-eabi-gcc --version
arm-none-eabi-as --version
arm-none-eabi-ld --version
arm-none-eabi-objdump --version
arm-none-eabi-readelf --version
qemu-system-arm --version
gdb-multiarch --version
make --version
```

## 3. Install GDB Dashboard

GDB Dashboard provides a visual debugging interface inside GDB.

It displays:

- Breakpoints
- Expressions
- History
- Memory
- Registers
- Source
- Stack
- Threads
- Variables

Download the GDB Dashboard configuration:

```bash
wget -P ~ https://github.com/cyrus-and/gdb-dashboard/raw/master/.gdbinit
```

The configuration file will be installed at:

```bash
~/.gdbinit
```

Restart GDB to load the dashboard.

GitHub: https://github.com/cyrus-and/gdb-dashboard

**Note:** If you already have a `~/.gdbinit` file, back it up before downloading this configuration.

## 4. Project Structure

```text
arm-m-assembly/
│
├── foo.S
├── map.ld
├── Makefile
├── README.md
│
└── Generated Files
    ├── foo.o
    ├── foo.elf
    ├── foo.elf.lst
    └── foo.elf.debug
```

## 5. Build and Run Using QEMU

Build the project and start QEMU:

```bash
make qemu
```

The Makefile performs the following operations:

1. Assemble the ARM assembly source file.
2. Link the object file using the linker script.
3. Generate the disassembly listing.
4. Generate ELF debugging information.
5. Start the QEMU ARM emulator.

The assembler command:

```bash
arm-none-eabi-as -mthumb -mcpu=cortex-m3 -g -c foo.S -o foo.o
```

**Note:** When using `arm-none-eabi-as` directly, use `-g` to generate debugging information. `-ggdb` is a GCC compiler-driver option.

### QEMU Command Explanation

```bash
qemu-system-arm \
    -S \
    -M stm32vldiscovery \
    -cpu cortex-m3 \
    -nographic \
    -kernel foo.elf \
    -gdb tcp::1234
```

| Option | Description |
|---|---|
| `-S` | Stop CPU execution at startup |
| `-M` | Specify emulated machine |
| `-cpu` | Specify CPU model |
| `-nographic` | Disable graphical display |
| `-kernel` | Load ELF executable |
| `-gdb tcp::1234` | Open GDB server on port 1234 |

### Exit QEMU

Press:

```text
Ctrl + A
```

Then press:

```text
X
```

## 6. Debug Using GDB

Keep QEMU running in the first terminal.

Open another terminal in the project directory and execute:

```bash
make gdb
```

This executes:

```bash
gdb-multiarch -q foo.elf -ex "target remote localhost:1234"
```

GDB connects to the QEMU GDB server.

### Useful GDB Commands

| Command | Description |
|---|---|
| `info registers` | Display CPU registers |
| `info reg r0 r1 r2 r3` | Display selected registers |
| `stepi` | Execute one machine instruction |
| `nexti` | Execute next instruction |
| `continue` | Resume execution |
| `x/10i $pc` | Display 10 instructions from PC |
| `disassemble reset_handler` | Disassemble a function |
| `break reset_handler` | Set breakpoint |
| `print $r1` | Display register value |
| `quit` | Exit GDB |

### GDB Dashboard

After installing GDB Dashboard, run:

```bash
make gdb
```

The dashboard provides a visual interface displaying CPU registers, source code, stack, threads, and other debugging information.

To view dashboard commands:

```gdb
help dashboard
```

## 7. Clean Generated Files

Remove generated files:

```bash
make clean
```

## 8. Resources

Refer to the following resources when progressing through the course:

1. [Cortex-M for Beginners - 2017_EN_v2.pdf](https://community.arm.com/cfs-file/__key/telligent-evolution-components-attachments/01-2057-00-00-00-01-28-35/Cortex_2D00_M-for-Beginners-_2D00_-2017_5F00_EN_5F00_v2.pdf)
2. [Arm_Cortex-M_Processor_Comparison_Table.pdf](https://documentation-service.arm.com/static/655e085f2c8b3557fee7048f?token=)
3. [ARM Architecture Reference Manual Thumb-2 Supplement](https://documentation-service.arm.com/static/661d03b55d66282bc2cf7868?token=)

## 9. Documentation

### GNU Assembler

- [GNU AS Documentation](https://ftp.gnu.org/old-gnu/Manuals/gas/html_chapter/as_toc.html)

### Cortex-M3 Instructions

- [Cortex-M3 Instructions](https://developer.arm.com/documentation/ddi0337/h/programmers-model/instruction-set-summary/cortex-m3-instructions)

### STM32VL Discovery

- [STM32F100x Reference Manual](https://www.st.com/resource/en/reference_manual/cd00246267-stm32f100xx-advanced-arm-based-32-bit-mcus-stmicroelectronics.pdf)
- [STM32F100x Datasheet](https://www.st.com/resource/en/datasheet/stm32f100cb.pdf)

### Cortex-M3 Documentation

- [Cortex-M3 Devices Generic User Guide](https://developer.arm.com/documentation/dui0552/latest/)

## 10. Copyright

Copyright © 2025 pyjamabrah.com. All Rights Reserved.