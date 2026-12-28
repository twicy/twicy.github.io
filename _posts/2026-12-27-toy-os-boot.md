---
title: "Toy OS Worklog 1: From BIOS to Protected Mode"
topic: Operating System and Kernel Bypassing
summary_by: OpenAI Codex
description: >-
  In Bochs, I follow toy-os from the BIOS through the master boot record
  (MBR) to the loader. The MBR writes an “M” to the screen in real mode,
  and the loader writes a “P” one row below it in 32-bit protected mode.
  Tracing those two writes to VGA memory shows how x86 segmentation
  works and when the CPU checks access rights.
---

# Toy OS Worklog 1: From BIOS to Protected Mode

This is the first in a series of worklogs on building [toy-os][revision],
a 32-bit x86 operating system I wrote to revisit core OS concepts.
Here's the part of the boot process we'll walk through in this post.

**BIOS → Master Boot Record (MBR) → Loader**

## Preparations

I chose Bochs as my emulator. QEMU supports more CPU architectures
and can run much faster with hardware acceleration, but it seems like
almost everyone who blogs about building a toy OS chooses Bochs for a
reason. Bochs trades speed for strict, instruction-by-instruction
x86/x86-64 emulation. Its [built-in debugger][debugger] lets me step
through the boot process one instruction at a time.

The [emulated PC][bochs] has one CPU, 32 MiB of RAM, a keyboard, a VGA
display, and an ATA disk backed by `toy-os.img` (20,160 sectors of 512
bytes each).

On a very high level, we use tools on the host machine (`nasm`, `dd`,
and later `gcc`) to [build toy-os and write it to a disk image][first-make].
That's the same disk image the emulated PC reads our programs from.

## Stage 0 — BIOS

The CPU is the absolute heart of a computer. Once we power it on, it
starts executing one instruction after another, thanklessly. All it
cares about is fetching instructions and data from somewhere, doing
arithmetic, and putting the results back, with some pipelining and
reordering in the middle.

Long before it gets to execute any toy-os code, the CPU has to know
where to fetch its very first instruction. That starting point is
hardwired.
At power-on, the code segment register (`CS`) and the instruction
pointer (`IP`) are set to `0xf000` and `0xfff0`, respectively.
`IP` is what x86 calls the program counter. Together, `CS` and `IP`
give us the logical address of the next instruction, written as
`CS:IP`. In our case, that's `f000:fff0`.

We can see this for ourselves by checking the CPU's state in Bochs
at `t=0` and again at `t=1`, after we step through one instruction
with `s`.

![At t=0, Bochs shows CS:IP at f000:fff0 and decodes the bytes ea 5b e0 00 f0 as jmpf 0xf000:e05b.](/assets/images/posts/toy-os-boot/reset.png)

![After a single step, Bochs shows t=1 and the next instruction, xor ax, ax, at f000:e05b.](/assets/images/posts/toy-os-boot/reset-step.png)

In fact, the CPU fetches that first instruction from ROM, while our
own code will run in DRAM. ROM is nonvolatile, so it retains its
contents even when we turn the power off. The program that lives there
is the Basic Input/Output System (BIOS). It's the first to carry the
baton in this relay.

The BIOS runs a power-on self-test (POST) to find out what hardware is
present and whether it's working. It reports any problems it detects and
initializes the devices.

Also, notice that the first instruction is simply a far jump to another
memory location. Bochs decodes `ea 5b e0 00 f0` as
[`jmpf 0xf000:e05b`](https://pdos.csail.mit.edu/6.828/2014/readings/i386/JMP.htm).
Sure enough, at `t=1` we're at `f000:e05b`.

That's no random memory location. The jump lands at physical address
`0xfe05b`, right in the `0xf0000`–`0xfffff` range where Bochs maps
the [BIOS ROM][rom].
Actually, the BIOS reserves some memory for its own use, and we as
OS programmers need to know which areas are available to us and
which aren't.

![In the first MiB of our emulated PC's memory, toy-os can use 0x500 through 0x9fbff between the BIOS data areas. The VGA region spans 0xa0000 through 0xbffff, with the top-left text cell at 0xb8000.](/assets/images/posts/toy-os-boot/map-bios.svg)

The BIOS finishes booting from our disk by loading the MBR at
`0x7c00`, checking its signature, and jumping there to run our code.

> ### BIOS interrupts
>
> It's worth mentioning that the BIOS installs its own interrupt
> handlers. Peeking ahead, I used a [BIOS video interrupt][scroll]
> in the MBR to clear the VGA screen.
>
> ```nasm
> mov ax,0600h    ; AH=06h scrolls up, AL=0 clears the window
> ; ... set the color in BH and the window corners in CX and DX ...
> int 10h         ; ← BIOS video interrupt
> ```
>
> In a later version of the loader, I also used a BIOS interrupt
> to query the physical memory map.
>
> ```nasm
> ; ... ES:DI points to the buffer. EBX is 0 on the first call ...
> mov eax, 0xe820               ; Query the system memory map
> mov edx, 0x534d4150           ; 'SMAP' signature
> mov ecx, MEM_MAP_ENTRY_SIZE   ; 20 bytes in my loader
> int 0x15                      ; ← BIOS interrupt
> ```
>
> Each successful [E820 call](https://uefi.org/specs/ACPI/6.5/15_System_Address_Map_Interfaces.html#int-15h-e820h-query-system-address-map)
> gives us the start, length, and type of one memory range. The type
> tells us whether the BIOS considers it usable RAM.

## Stage 1 — The master boot record

To boot from our disk, the BIOS has to locate the MBR. In toy-os, the
MBR is just a 512-byte program that ends with a magic signature. To be
more specific, the [Bochs BIOS](https://github.com/bochs-emu/Bochs/blob/ded7802f801a288b7056a020cfdde852a0583226/bochs/bios/rombios.c#L8343-L8392)
reads the first sector of the drive into memory at `0x7c00`. Once all
512 bytes are in RAM, it checks that the last two bytes are `0x55`
and `0xaa`, in that order.

Let's check `toy-os.img` directly.

```console
$ od -An -tx1 -j 510 -N 2 toy-os.img
 55 aa
```

So yes, even if you fill the first 510 bytes with random data and end
the sector with `55 aa`, the BIOS will still treat it as a bootable
MBR and jump to it. The CPU might run into an invalid opcode almost
immediately.

Also, notice how hard it is to write a program that's exactly 512 bytes
long. So instead, we write our stuff, pad it with zeros to 510 bytes,
and put `55 aa` in the last two bytes.

```nasm
times 510-($-$$) db 0
db 0x55,0xaa
```

In [NASM](https://www.nasm.us/doc/nasm03.html#section-3.5), `$` is
the assembly position at the start of the current line, and `$$` is
the start of the current section. In other words, `$-$$` tells us how
many bytes we've used so far. In my [first MBR][first], that was 142
bytes. So `times` gives us `510 - 142 = 368` zero bytes, and the last
`db` gives us the signature.

![The BIOS loads sector 0 into 0x7c00 through 0x7dff. That leaves RAM from 0x500 to 0x7bff below the MBR and from 0x7e00 to 0x9fbff above it. The stack grows down from 0x7c00.](/assets/images/posts/toy-os-boot/map-mbr.svg)

Since I didn't use a partition table on this disk, I had all 510 bytes
before the signature for code and data. Even so, there's precious
little room for ... well, anything. I couldn't even fit all the code
I wanted for loading the OS in there. So the MBR is just the “vanguard”
of the loader, which is itself the vanguard of the OS.

In that first version, the MBR calls `read_disk` with three arguments.

- **`EAX`** holds the loader's starting logical block address (LBA).
- **`BX`** holds the destination offset, `0x900`.
- **`CX`** tells `read_disk` how many sectors to read. We started with
  one sector here. As the loader grew, I [increased the count to four][mbr].

```nasm
mov eax,LOADER_START_SECTOR    ; LBA 2 on disk
mov bx,LOADER_BASE_ADDR        ; 0x900 in RAM
mov cx,1                       ; One sector
call read_disk
jmp LOADER_BASE_ADDR
```

`read_disk` uses **port-mapped I/O**. The `out` instruction sends the
ATA read command in `AL` to the port in `DX`.

```nasm
mov dx,0x1f7
mov al,0x20
out dx,al
```

Once `read_disk` is done, the MBR relinquishes control to the loader
by jumping to `0x900`. That's where the CPU starts executing the loader.

> The address `0x7c00` goes back at least as far as the original IBM
> PC (5150). In [IBM's 1981 BIOS listing, page A-20](https://www.minuszerodegrees.net/manuals/IBM_5150_Technical_Reference_6025005_AUG81.pdf#page=213),
> the `INT 19h` handler reads the first sector of a floppy disk into
> `0000:7c00` and jumps there if the read succeeds.

## Stage 2 — The loader

### Real mode

Although toy-os is a 32-bit OS, our x86 CPU starts up in **real mode**.
The BIOS hands control to the MBR in real mode, and our first loader
never switches out of it.

Operands and address offsets *default* to 16 bits for compatibility
with the [Intel 8086][8086]. We can still use 32-bit registers, though.

> In fact, we just used `EAX` to pass the LBA to `read_disk`. Here's how
> NASM encoded `mov eax,LOADER_START_SECTOR` in our MBR.
>
> ```text
> 66 b8 02 00 00 00
> ```
>
> That first byte, `0x66`, is the [operand-size override prefix][bits].
> For this instruction, it tells the CPU to use `EAX` and read a four-byte
> immediate value. The address-size override has its own prefix, `0x67`.

Real-mode addressing in our MBR and loader is simple. To find the
address of the next instruction, we shift the value in `CS` left by
four bits to get the segment base. `IP` gives us the offset from that
base. In other words, we get `addr = (CS << 4) + IP`.

Note that different `CS:IP` combinations can land on the same byte in
memory. Bochs shows `0000:0900` when we jump to the loader.

| `CS:IP` | Segment base + offset | Physical address |
| --- | --- | --- |
| `0000:0900` | `0x0000 + 0x0900` | `0x900` |
| `0090:0000` | `0x0900 + 0x0000` | `0x900` |

We use the same arithmetic in the MBR to write to the VGA screen.
We can control what's on the screen by writing to VGA memory
(`0xa0000` through `0xbffff`). In our text mode, the top-left cell
starts at `0xb8000`.

```nasm
mov ax,0xb800
mov gs,ax
; ... clear the screen with int 10h ...
mov byte [gs:0x00],'M'
mov byte [gs:0x01],0xA4
```

Here, `GS` gives us the segment, and the number after the colon gives
us the offset. Essentially, the `M` goes to `(0xb800 << 4) + 0 = 0xb8000`,
while its display attribute goes to `(0xb800 << 4) + 1 = 0xb8001`.

### Protected mode and segmentation

In real mode, any program can load a new value into `GS` and write over
another program's memory, intentionally or accidentally. Segments can
still overlap in protected mode. What changes is who gets to define
them and who can use them.

Like paging, which I'm more familiar with, **segmentation** is a
collaboration between software and hardware.

- **Software** defines each segment's base, limit, and access rights in
  an 8-byte **segment descriptor**. Our loader puts these descriptors
  in the **Global Descriptor Table (GDT)**.
- **Hardware** now treats the value we load into a segment register
  as a **segment selector**. The CPU uses it to look up a descriptor
  and check access rights. Adding the offset to the base in that
  descriptor translates a **logical address** (selector and offset)
  into a **linear address**.

Here's how I laid out the GDT in [`loader.S`][protected-loader], with
the two halves of each descriptor on one line.

```nasm
GDT_BASE:
; Entry 0 is reserved.
RESV_DESC:  dd 0, 0
; Base = 0
CODE_DESC:  dd DESC_CODE_LOW_32,  DESC_CODE_HIGH_32
DATA_DESC:  dd DESC_DATA_LOW_32,  DESC_DATA_HIGH_32
; Base = 0xb8000
VIDEO_DESC: dd DESC_VIDEO_LOW_32, DESC_VIDEO_HIGH_32
times 60 dq 0

GDT_SIZE  equ $ - GDT_BASE
GDT_LIMIT equ GDT_SIZE - 1

GDT_PTR:
    dw GDT_LIMIT
    dd GDT_BASE
```

Here are some of the access rights I set in the GDT.

- The code segment is readable and executable, while the data and
  video segments are readable and writable.
- I set the descriptor privilege level (DPL) in [`VIDEO_DESC`][video-desc]
  to 0, so a program running at ring 3 can't load the video selector
  into `GS`.

### Segmentation example — `SELECTOR_VIDEO`

Note that `VIDEO_DESC` is entry 3 in the GDT, counting from zero.
It gives our video segment a base of `0xb8000` with a limit (last
valid offset) of `0x7fff`.

Once in protected mode, our [loader][video-write] writes the letter
`P` and its attribute one row below the `M`. Each row has 80 cells at
two bytes apiece, so the `P` goes at offset `80 * 2 = 160` and its
attribute at offset 161.

Here's how our loader defines and uses the video selector, with the
bit positions from [`boot.inc`][selectors] filled in.

```nasm
SELECTOR_VIDEO equ (3 << 3) + (0b << 2) + (00b << 0)

mov ax, SELECTOR_VIDEO
mov gs, ax
mov byte [gs:160], 'P'
mov byte [gs:161], 0xA4
jmp $
```

`mov ax, SELECTOR_VIDEO` puts `0x18` in `AX`. In real mode, we loaded
`GS` with `0xb800`. In protected mode, the value we're about to load
into `GS` is a 16-bit [selector][selector-format] with three fields.

| Bits | Field | Value in `0x18` |
| --- | --- | --- |
| 15–3 | Index | `0x18 >> 3 = 3`, our `VIDEO_DESC` entry |
| 2 | Table indicator (TI) | `0` selects the GDT. `1` would select the Local Descriptor Table (LDT). |
| 1–0 | Requested privilege level (RPL) | `0x18 & 3 = 0` |

![For gs:160, GS holds 0x18, with index 3, TI 0 and RPL 0. The GDT starts at 0x903, so VIDEO_DESC is at 0x91b. Adding the offset 160 to the video segment base 0xb8000 gives 0xb80a0, the first cell of the second row.](/assets/images/posts/toy-os-boot/segmentation.svg)

There are two steps.

**`mov gs, ax`** tells the CPU's segmentation unit to look up GDT
entry 3. Our GDT starts at `0x903`. Each descriptor takes up 8 bytes.

```text
Address of VIDEO_DESC = GDT base + index * descriptor size
                      = 0x903 + 3 * 8 = 0x91b
```

At `0x91b`, the CPU finds a base of `0xb8000`, a limit of `0x7fff`,
and a DPL of 0. Before loading `GS`, it [checks][privilege] whether
`max(CPL, RPL) <= DPL` for this data segment.

> - **CPL** is the current privilege level, stored in the low two bits
>   of `CS`. Ring 0 is the most privileged and ring 3 the least.
> - **DPL** is the descriptor privilege level we set in the GDT entry.
> - **RPL** is the requested privilege level in the selector. For
>   example, ring 0 code can set the RPL to 3 to restrict its own
>   access when handling a request on behalf of a ring 3 program.

Could a ring 3 program put the very same `0x18` in `AX`? Sure! The
selector's RPL would be 0, but the program's CPL would still be 3.
Since `max(3, 0) <= 0` is false, `mov gs, ax` would raise a general
protection fault (`#GP`).

Our loader runs at ring 0, so `max(0, 0) <= 0` is true.
Once the checks pass, the CPU caches the base, limit, and access rights
in the hidden part of `GS`. Here's what [`sreg` in Bochs][debugger]
shows right after our loader executes `mov gs, ax`.

```text
gs:0x0018, dh=0x00c0930b, dl=0x80000007, valid=1
    Data segment, base=0x000b8000, limit=0x00007fff, Read/Write, Accessed
```

**`mov byte [gs:160], 'P'`** uses those cached values. The segment
is writable, and `160` (`0xa0`) is within the limit. Adding that
offset to the segment base gives us the linear address
`0xb8000 + 0xa0 = 0xb80a0`. The attribute goes to the next byte,
`0xb80a1`.

Could we have written `mov byte [0xb80a0], 'P'` instead? Yes! That
instruction uses `DS` by default, and our loader has already set
`DS` to the data segment selector. We gave that segment a base of
zero. In other words, the offset itself is the linear address.

Once again, segments can overlap, and ours overlap a lot. Notice that
Bochs calls our video segment a `Data segment`. So what makes it a
*video* segment? I set its base to `0xb8000`, the start of VGA text
memory, and called its descriptor `VIDEO_DESC`.

In other words, we decide what each segment is for. The CPU enforces
the bounds and access rights we set in its descriptor. Our data segment
covers the entire video segment, so we can write to the same byte
through either one as long as the segment we use allows the write.

> [32-bit x86 Linux](https://github.com/torvalds/linux/blob/a79543c10b2022bbe6bc557a4c2f945f3b959e9e/arch/x86/kernel/cpu/common.c#L228-L231)
> uses the **flat memory model** for its main code and data segments.
> With a base of 0, a limit field of `0xfffff`, and 4 KiB granularity,
> each spans the full 4 GiB address space. Basically, Linux makes
> very limited use of segmentation here.

## Coming up next

We've seen how the BIOS and the MBR work, and we've covered part of
the loader's job. Here are my main takeaways.

- The BIOS reads the MBR from disk into memory, checks its signature,
  and hands over control by jumping to `0x7c00`.
- The MBR is too small to do much on its own, so it reads the loader
  from disk into memory and jumps to `0x900`.
- Part of the loader's job is to enter protected mode.

In the next post, I'll dig into how we enable paging, load the
toy-os kernel, and jump to its entry point!

## References

1. Daniel P. Bovet and Marco Cesati. [Understanding the Linux Kernel](https://www.oreilly.com/library/view/understanding-the-linux/0596005652/ch02.html), 3rd ed., Chapter 2, “Memory Addressing.” O'Reilly, 2005.
2. 郑钢. [操作系统真象还原](https://book.douban.com/subject/26745156/), Chapters 2–4. 人民邮电出版社, 2016.
3. navi. [从零开始写 OS 内核（序篇）](https://segmentfault.com/a/1190000040124650). SegmentFault, 2021.
4. Intel. *Intel 64 and IA-32 Architectures Software Developer's Manual*, Vol. 3A, [§3.4.2 on segment selectors][selector-format] and [§6.6 on privilege checks for data segments][privilege].
5. IBM. [IBM Personal Computer Technical Reference](https://www.minuszerodegrees.net/manuals/IBM_5150_Technical_Reference_6025005_AUG81.pdf#page=213), August 1981, p. A-20, “Boot Strap Loader.”
6. Bochs. [BIOS boot routine](https://github.com/bochs-emu/Bochs/blob/ded7802f801a288b7056a020cfdde852a0583226/bochs/bios/rombios.c#L8343-L8392) and [internal debugger][debugger].
7. NASM. [Expressions](https://www.nasm.us/doc/nasm03.html#section-3.5) and [the `BITS` directive][bits].

[revision]: https://github.com/twicy/toy-os/tree/0f254c8670bdb9639ea8cba1c1d739af895b6379
[bochs]: https://github.com/twicy/toy-os/blob/0f254c8670bdb9639ea8cba1c1d739af895b6379/bochs_setup.txt
[first]: https://github.com/twicy/toy-os/blob/b5e42cb1a695b14231e01e9cc796e166a1f8ad93/mbr.S
[first-make]: https://github.com/twicy/toy-os/blob/b5e42cb1a695b14231e01e9cc796e166a1f8ad93/Makefile
[protected-loader]: https://github.com/twicy/toy-os/blob/0f254c8670bdb9639ea8cba1c1d739af895b6379/loader.S#L1-L26
[mbr]: https://github.com/twicy/toy-os/blob/0f254c8670bdb9639ea8cba1c1d739af895b6379/mbr.S
[selectors]: https://github.com/twicy/toy-os/blob/0f254c8670bdb9639ea8cba1c1d739af895b6379/boot.inc#L75-L88
[video-desc]: https://github.com/twicy/toy-os/blob/0f254c8670bdb9639ea8cba1c1d739af895b6379/boot.inc#L58-L73
[video-write]: https://github.com/twicy/toy-os/blob/0f254c8670bdb9639ea8cba1c1d739af895b6379/loader.S#L59-L66
[selector-format]: https://cdrdv2-public.intel.com/835754/253668-sdm-vol-3a.pdf#page=91
[privilege]: https://cdrdv2-public.intel.com/835754/253668-sdm-vol-3a.pdf#page=172
[bits]: https://www.nasm.us/doc/nasm08.html#section-8.1
[debugger]: https://bochs.sourceforge.io/doc/docbook/user/internal-debugger.html
[8086]: https://cdrdv2-public.intel.com/782149/253665-sdm-vol-1.pdf#page=35
[scroll]: https://fd.lod.bz/rbil/interrup/video/1006.html
[rom]: https://bochs.sourceforge.io/doc/docbook/user/bochsrc.html
