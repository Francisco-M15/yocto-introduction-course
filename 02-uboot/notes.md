# HW02 — U-Boot build from source (Raspberry Pi 4)

U-Boot v2026.07 built from source, booted from a hand-made SD card up to the `U-Boot>` prompt.

| File | Content |
|---|---|
| `build.log` | Output of the U-Boot build |
| `boot.log` | Serial output, from power-on to the `U-Boot>` prompt |
| `notes.md` | Procedure and answers to the task questions |

## Part 1 — Build the binaries

### 1.1 Clone the source

```bash
git clone --depth=1 --branch v2026.07 https://github.com/u-boot/u-boot.git
cd u-boot
```

I used v2026.07, the release shown in the lecture.

**What is the trade-off between a full clone and a shallow, single-branch clone? When would each matter?**

A full clone downloads the whole history. It takes longer and uses more disk, but it lets me switch
versions and find out when something changed, which matters when developing. A shallow clone
downloads a single version. It is faster and smaller, and it is enough to build a known release, as
in this task.

### 1.2 Identify the board

From `doc/board/broadcom/raspberrypi.rst`:

- **Architecture:** 64-bit (ARM64)
- **`defconfig`:** `rpi_arm64_defconfig`

### 1.3 Install the toolchain

The board is 64-bit, so it needs the **ARM64** cross toolchain. I used the Ubuntu 24.04 package,
`aarch64-linux-gnu-gcc` 13.3.0:

```bash
sudo apt install build-essential crossbuild-essential-arm64 bison flex bc libssl-dev libgnutls28-dev
```

### 1.4 Configure the build

```bash
make O=build rpi_arm64_defconfig
```

### 1.5 Select the cross-compiler

```bash
export CROSS_COMPILE=aarch64-linux-gnu-
export ARCH=arm64
```

### 1.6 Build and collect the outputs

```bash
make O=build -j$(nproc) 2>&1 | tee build.log
mkdir -p ../boot-files/overlays
cp build/u-boot.bin build/arch/arm/dts/bcm2711-rpi-4-b.dtb ../boot-files/
```

**What is the DTB filename pattern, and what would the file be called for a Raspberry Pi 2 Model B?**

The pattern is `<SoC>-rpi-<model>-<variant>.dtb`. For a Raspberry Pi 2 Model B it is
`bcm2836-rpi-2-b.dtb`.

## Part 2 — Prepare the binaries and flash the SD card

### 2.1 Fetch the firmware

```bash
cd ..
git clone --depth=1 --single-branch --branch master https://github.com/raspberrypi/firmware.git
```

On the Raspberry Pi the GPU boots first and runs closed-source firmware, which then loads U-Boot on
the ARM cores. That is why both the firmware and U-Boot are needed.

### 2.2 Copy the right blobs

```bash
cp firmware/boot/start4.elf firmware/boot/fixup4.dat boot-files/
cp firmware/boot/overlays/disable-bt.dtbo boot-files/overlays/
```

**Which of these does the Rpi 4 need, and which does it skip? Why is the `start*.elf` filename
different across models?**

The Raspberry Pi 4 needs `start4.elf`, `fixup4.dat` and the `disable-bt` overlay. It skips
`bootcode.bin`, which only the Raspberry Pi 1, 2 and 3 need.

`start*.elf` is the GPU firmware and it depends on the SoC. The Raspberry Pi 4 has its own build,
`start4.elf`, while the Raspberry Pi 1, 2 and 3 use `start.elf`.

### 2.3 Write `config.txt`

```ini
enable_uart=1
kernel=u-boot.bin
arm_64bit=1
dtoverlay=disable-bt
```

### 2.4 Format the SD card

I identified the card with `lsblk` before formatting it (`/dev/sdX` below):

```bash
sudo umount /dev/sdX1
sudo parted /dev/sdX --script mklabel msdos mkpart primary fat32 1MiB 100%
sudo mkfs.vfat -F 32 /dev/sdX1
```

### 2.5 Copy the boot files

```bash
sudo mkdir -p /mnt/boot
sudo mount /dev/sdX1 /mnt/boot
sudo cp -r boot-files/. /mnt/boot/
sync
sudo umount /mnt/boot
```

### 2.6 Boot the board

I connected a USB-to-serial adapter to GPIO 14 (TX), GPIO 15 (RX) and GND, opened the console at
115200 baud and powered the board:

```bash
tio -b 115200 --log --log-file boot.log /dev/ttyUSB0
```

The board reached the prompt. The build date and the compiler in `boot.log` confirm that it is
running the U-Boot I built:

```text
U-Boot> version
U-Boot 2026.07 (Dec 29 2026 - 18:09:37 -0300)

aarch64-linux-gnu-gcc (Ubuntu 13.3.0-6ubuntu2~24.04.2) 13.3.0
```
