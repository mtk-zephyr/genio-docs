# Running Zephyr alongside Linux with Jailhouse on Genio 510 and Genio 700 EVKs

**User Guide**

| | |
|---|---|
| Document status | Unreleased; revision 26.1 is the latest release (see the revision history) |
| Applies to | Genio 510 EVK (MT8370), Genio 700 EVK (MT8390) |
| Software | IoT Yocto with the `jailhouse` feature (see Section 3.1); MediaTek Jailhouse `v26.1`; MediaTek Zephyr and MediaTek Zephyr Samples `v26.1` (Zephyr 4.5.0) with Zephyr SDK 1.0.1 |
| License | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Last updated | 2026-12-15 |

---

## Contents

1. [Introduction](#1-introduction)
2. [Requirements](#2-requirements)
3. [Building the Linux image with Jailhouse](#3-building-the-linux-image-with-jailhouse)
4. [Flashing the board](#4-flashing-the-board)
5. [Building Zephyr applications](#5-building-zephyr-applications)
6. [Running Zephyr under Jailhouse](#6-running-zephyr-under-jailhouse)
7. [Running the MediaTek Zephyr Samples](#7-running-the-mediatek-zephyr-samples)
8. [A watchdog for the cells](#8-a-watchdog-for-the-cells)
9. [Troubleshooting](#9-troubleshooting)
10. [Reference](#10-reference)
11. [Related documentation](#11-related-documentation)

---

## 1. Introduction

### 1.1 Purpose and scope

This guide explains how to build, flash and run a mixed-criticality system on
a MediaTek Genio 510 or Genio 700 Evaluation Kit (EVK): Linux runs as the main
operating system, and the Zephyr real-time operating system runs next to it
on dedicated CPU cores, isolated by the Jailhouse partitioning hypervisor.

It covers the complete workflow on your own Linux workstation:

- building an IoT Yocto image that includes Jailhouse, with the `jailhouse`
  feature of IoT Yocto;
- flashing the image with the Jailhouse device-tree overlay;
- building Zephyr applications and MediaTek Zephyr Samples;
- enabling Jailhouse, running Zephyr in a cell, and watching its console;
- running Zephyr on a Cortex-A78 core, on two Cortex-A55 cores (SMP), with
  the audio front end (AFE), and with RPMsg to Linux;
- giving each Zephyr cell a watchdog, and restarting the cells that fail.

The generic IoT Yocto steps (host preparation, fetching the BSP, flashing
tools, board connection) are described in the
[IoT Yocto Get Started guide][iot-get-started]. This guide refers to it
instead of repeating it, and describes only what is specific to Jailhouse and
Zephyr.

### 1.2 Audience

This guide is for embedded software engineers who evaluate or develop on the
Genio 510 or Genio 700 EVK. It assumes that you are familiar with the Linux
command line, with building images with the Yocto Project, and with the
basics of Zephyr application development.

### 1.3 How the pieces fit together

```
 +------------------------------------------------------------------------+
 |                         Genio EVK (MT8370 / MT8390)                    |
 |                                                                        |
 |   Root cell: Linux (IoT Yocto)          Inmate cell "zephyr": Zephyr   |
 |   - most CPUs, all other devices        - 1 or 2 dedicated CPUs        |
 |   - manages Jailhouse                   - 8 MiB of RAM                 |
 |     (jailhouse enable / cell ...)       - UART1, GPIO 38/40, (AFE)     |
 |   - console: UART0                      - console: UART1               |
 |                                                                        |
 |   ------------------------------------------------------------------   |
 |                   Jailhouse hypervisor (4 MiB of RAM)                  |
 |   CPU and memory partitioning, interrupt routing, and per-pin          |
 |   mediation of the shared GPIO, EINT and clock gate registers          |
 +------------------------------------------------------------------------+
```

The system starts as a normal Linux system. Jailhouse does not run until you
enable it:

1. Linux boots. The Jailhouse device-tree overlay has already kept the
   hypervisor and inmate memory away from Linux.
2. You load the Jailhouse driver and **enable** the hypervisor with the
   *root cell* configuration. Linux keeps running, now as the root cell.
3. You **create** a Zephyr *cell* from its cell configuration. Jailhouse takes
   the cell's CPUs, memory and devices away from Linux.
4. You **load** the Zephyr image into the cell's memory and **start** the
   cell. Zephyr boots on its CPUs and prints to UART1.
5. You can stop, reload and restart the cell as often as you like, without
   rebooting Linux. Destroying the cell gives its resources back to Linux.

Nothing of this persists across a reboot: after each boot, Jailhouse must be
enabled again and the cell created, loaded and started again.

### 1.4 Conventions

- Commands are marked with where they run:
  - **Host**: your Linux workstation;
  - **Board**: a root shell on the EVK, opened with `adb shell` (see
    [Section 4.4](#44-verifying-the-image-on-the-board)).
- `<...>` marks a value to replace. Where commands differ between the boards,
  both variants are given, or the difference is listed in a table.
- Paths such as `$PROJ_ROOT` and `$BUILD_DIR` follow the IoT Yocto Get
  Started guide.

> **Note:** Notes give additional information.
>
> **Caution:** Cautions describe actions that can lose data or need care.

---

## 2. Requirements

### 2.1 Supported boards

| Board | SoC | CPUs | DRAM | Hostname |
|---|---|---|---|---|
| Genio 510 EVK | MT8370 | CPU 0-3: Cortex-A55; CPU 4-5: Cortex-A78 | 4 GiB | `genio-510-evk` |
| Genio 700 EVK | MT8390 | CPU 0-5: Cortex-A55; CPU 6-7: Cortex-A78 | 8 GiB | `genio-700-evk` |

CPU numbers in this guide are Linux logical CPU numbers. The Zephyr cells use
CPU 3 (Cortex-A55) by default; other cells use the Cortex-A78 or two
Cortex-A55 cores (see [Section 6.4](#64-choosing-a-cell)).

### 2.2 Software components

| Component | Source | Notes |
|---|---|---|
| IoT Yocto BSP | `https://gitlab.com/mediatek/aiot/bsp/manifest.git`, the tag of an IoT Yocto release that includes the `jailhouse` feature (see [Section 3.1](#31-preparing-the-host-and-fetching-the-bsp)) | Yocto Project 5.0 (Scarthgap), Linux 6.6 |
| `meta-mediatek-bsp` and `meta-rity` | Part of the BSP manifest | With the `jailhouse` distribution feature: the `jailhouse` recipe (MediaTek Jailhouse), the Jailhouse kernel support and the device-tree overlay `jailhouse.dtbo` (`meta-mediatek-bsp`), and Jailhouse in `rity-bringup-image` (`meta-rity`) |
| MediaTek Jailhouse | `https://github.com/mtk-jailhouse/jailhouse`, release tag `v26.1` on the branch `scarthgap` | Built by the `jailhouse` recipe from the release tag; you do not need to fetch it yourself |
| MediaTek Zephyr | `https://github.com/mtk-zephyr/mtk-zephyr`, tag `v26.1` on the branch `mtk-v4.5.0` | Zephyr 4.5.0 with the Genio board support |
| MediaTek Zephyr Samples | `https://github.com/mtk-zephyr/samples`, tag `v26.1` on the branch `mtk-v4.5.0` | West manifest repository; fetches MediaTek Zephyr at its tag `v26.1`, and its modules |
| Zephyr SDK | Installed with `west sdk install` | Version 1.0.1, as set in the tree's `SDK_VERSION` file; only the `aarch64-zephyr-elf` toolchain is needed |

MediaTek Zephyr, the Genio Zephyr tree, has a branch for each Zephyr release
it is based on: `mtk-v4.5.0` for Zephyr 4.5.0 and `mtk-v4.4.2` for
Zephyr 4.4.2. Development continues on `mtk-v4.5.0-next`. MediaTek Zephyr
Samples has the same branches. A branch moves on; this guide uses the tags
`v26.1`, which do not.

In the history of MediaTek Zephyr, the subjects of the Genio commits start
with `GENIO:`, and those of fixes backported from later Zephyr releases with
`BACKPORT:`. At `v26.1`, the tree has 32 Genio commits on
Zephyr 4.5.0, and no backports.

### 2.3 Host computer

**Yocto builds.** Follow the host requirements of the
[IoT Yocto Linux build environment][iot-build-env] page. At the time of
writing, MediaTek verifies builds on Ubuntu 22.04 LTS and asks for at least
400 GiB of free disk space and 64 GiB of RAM for a 16-core system.

**Zephyr builds.** MediaTek Zephyr is based on Zephyr 4.5.0, which needs at
least CMake 3.28, Python 3.12 and the devicetree compiler 1.4.6 (see the
[Zephyr Getting Started Guide][zephyr-gsg]). Ubuntu 24.04 LTS provides these
versions; on Ubuntu 22.04, install newer CMake and Python first. Zephyr builds
need a few GiB of disk space and no special amount of RAM.

You can use one workstation for both, or separate ones.

**Flashing and serial console.** Install the Genio tools (`genio-flash`),
`adb` and `fastboot`, the udev rules, and a serial terminal as described on
the [IoT Yocto Linux tool environment][iot-flash-env] page. This guide uses
`picocom`:

**Host**

```bash
sudo apt install picocom
```

Your user must be a member of the `dialout` group to open serial ports.

### 2.4 Hardware

- A Genio 510 EVK or Genio 700 EVK with its 12 V power adapter.
- Three micro-USB cables:

  | EVK connector | Purpose in this guide |
  |---|---|
  | **USB0** (`Micro USB D/L`) | Flashing, and `adb` access to Linux |
  | **UART0** (CN3200) | Linux console (and hypervisor messages) |
  | **UART1** (CN3201) | Zephyr console |

  Each UART connector has its own USB-to-UART bridge and appears on the host
  as a separate `/dev/ttyUSB<n>` device.
- Optional, for the samples: female-to-female jumper wires for the GPIO
  loopback (2 pins) and the audio (eTDM) loopbacks.

---

## 3. Building the Linux image with Jailhouse

### 3.1 Preparing the host and fetching the BSP

Follow these sections of the IoT Yocto Get Started guide:

1. [Linux build environment][iot-build-env]: install the host packages and
   the `repo` tool.
2. [Build from Source Code][iot-build-code], sections *Project Root*,
   *Download the Recipes* and *Configure Build Environment*. Use an IoT
   Yocto release that includes the `jailhouse` feature of
   [Section 3.2](#32-enabling-the-jailhouse-feature). Replace
   `<release-tag>` below with its manifest tag (`rity-scarthgap-v<version>`).

   > **Note:** As of December 2026, the `jailhouse` feature is not yet part
   > of a published IoT Yocto release, and the steps of this chapter need
   > one. Until it is, build Jailhouse with IoT Yocto v26.0 as described in
   > [Section 3.2](#32-enabling-the-jailhouse-feature), "With IoT Yocto
   > v26.0".

   The steps are:

   **Host**

   ```bash
   mkdir iot-yocto && cd iot-yocto
   export PROJ_ROOT=$(pwd)
   repo init -u https://gitlab.com/mediatek/aiot/bsp/manifest.git -b refs/tags/<release-tag>
   repo sync
   export TEMPLATECONF=$PROJ_ROOT/src/meta-rity/meta/conf/templates/default/
   source src/poky/oe-init-build-env build
   export BUILD_DIR=$(pwd)
   ```

   `oe-init-build-env` changes into the build directory. Run all `bitbake`
   and `bitbake-layers` commands in this guide from there, in a shell where
   you have sourced `oe-init-build-env`. In a new shell, change into the
   `iot-yocto` directory and repeat the four commands from `export PROJ_ROOT`
   onwards, without `repo init` and `repo sync`.

3. Optionally, set up `DL_DIR` and `SSTATE_DIR` outside the build directory
   (section *Setup DL_DIR and SSTATE_DIR*). This makes rebuilds faster and
   lets you remove the build directory without losing the downloads.

Jailhouse and Zephyr need no NDA repositories. Do not set `NDA_BUILD` unless
you need it for other reasons.

### 3.2 Enabling the Jailhouse feature

Jailhouse is part of the IoT Yocto layers as an optional distribution
feature, `jailhouse`, which is off by default. Add the following line to
`$BUILD_DIR/conf/local.conf`:

```
DISTRO_FEATURES:append = " jailhouse"
```

The leading space inside the quotes is required. No other layer and no
`IMAGE_INSTALL` line are needed: the feature adds Jailhouse to the image (see
[Section 3.3](#33-configuring-the-build)). Without this line, the build
contains nothing of Jailhouse, and the image is the stock IoT Yocto image.

The feature is supported on the Genio 510 EVK and the Genio 700 EVK only.
For any other machine, the build stops when it parses the recipes, with an
error that Jailhouse is not supported on that machine. For the Genio 1200
EVK, it is an error like the following (the path of the layer shortened):

```
ERROR: .../meta-mediatek-bsp/recipes-kernel/jailhouse/jailhouse_git.bb: jailhouse is in DISTRO_FEATURES, but Jailhouse is not supported on this SoC (mt8195, MACHINE genio-1200-evk). It is supported on the Genio 510 and Genio 700 EVKs (MACHINE genio-510-evk and genio-700-evk): remove jailhouse from DISTRO_FEATURES for this machine, or enable it per machine: DISTRO_FEATURES:append:genio-510-evk = " jailhouse".
ERROR: Parsing halted due to errors, see error messages above
```

For the other names of the two boards, such as `mt8370-evk` or
`genio-510-evk-norboot`, the error says to use `MACHINE=genio-510-evk` or
`genio-700-evk` instead.

If one `local.conf` builds several machines, turn the feature on for the
two boards only:

```
DISTRO_FEATURES:append:genio-510-evk = " jailhouse"
DISTRO_FEATURES:append:genio-700-evk = " jailhouse"
```

#### With IoT Yocto v26.0

IoT Yocto v26.0 (`rity-scarthgap-v26.0`) has no Jailhouse feature. With
v26.0, Jailhouse comes from the `meta-mediatek-experimental` layer and the
line `IMAGE_INSTALL:append = " jailhouse"` instead of the feature line. That
layer builds an earlier release of MediaTek Jailhouse, not v26.1 (the tag
`v26.1` on the branch `scarthgap`): it has no watchdog for the cells, and
its cells are named `zephyr`. With v26.0, follow revision 1.0 of this
guide (the release `v1.0` of genio-docs), which describes that hypervisor,
its cells and the Zephyr images that go with it. The layer is added with:

**Host**

```bash
git clone -b scarthgap https://gitlab.com/mediatek/aiot/rity/meta-mediatek-experimental.git $PROJ_ROOT/src/meta-mediatek-experimental
bitbake-layers add-layer $PROJ_ROOT/src/meta-mediatek-experimental
```

The overlay is then named `6.6-Genio-510-Jailhouse-DT.dtbo` or
`6.6-Genio-700-Jailhouse-DT.dtbo` instead of `jailhouse.dtbo`.

### 3.3 Configuring the build

#### Select the board

Set `MACHINE` as described in the IoT Yocto guide, for example in the shell
before you build:

**Host**

```bash
export MACHINE=genio-510-evk    # or: genio-700-evk
```

Jailhouse supports only these two machines among the Genio EVKs. Use these
names: the other names of the same boards, `mt8370-evk` and `mt8390-evk`,
are not supported, because the recipe installs the cells by the machine
name. With the feature on, the build stops for them as for any other
machine (see [Section 3.2](#32-enabling-the-jailhouse-feature)).

#### What the feature enables

The `jailhouse` feature of [Section 3.2](#32-enabling-the-jailhouse-feature)
turns on everything Jailhouse needs on these two machines:

| What | Effect |
|---|---|
| `jailhouse` package | The hypervisor firmware, the Jailhouse kernel module (`jailhouse.ko`), the `jailhouse` command-line tool, the eleven cell configurations of the board you build for (`MACHINE`), the demo inmates, and the cell restart daemon with its systemd unit (see [Section 8.4](#84-restarting-failed-cells)). It is installed in `rity-bringup-image` and the images based on it. |
| Linux kernel patches and configuration | Kernel symbol exports for the Jailhouse driver; the kernel stays at EL1 (no VHE) so that Jailhouse can take over EL2; the `mtk-jh-rproc` remote processor driver, a module that loads when Jailhouse is enabled, and RPMsg support (see [Section 7.4](#74-rpmsg-with-linux)); virtual PCI support |
| Device-tree overlay `jailhouse.dtbo` | Removes the hypervisor and inmate memory from Linux. It is built with the image but must be selected when you flash (see [Section 4.3](#43-flashing-with-the-jailhouse-overlay)) |

#### Optional settings

These settings are not required. They reduce build time and resource use.

- **Leave out heavy debug tools.** `rity-bringup-image` includes
  `packagegroup-rity-debug`, whose `bcc`, `bpftrace` and `perfetto` packages
  are large builds (`bcc` and `bpftrace` build the Clang/LLVM compiler for the
  target). Jailhouse and Zephyr do not need them. To leave them out, add to
  `local.conf`:

  ```
  RDEPENDS:packagegroup-rity-debug:remove = "bcc bpftrace perfetto"
  ```

- **Limit parallelism on hosts with less memory than recommended.** Building
  with many parallel tasks can run the host out of memory. For example, on a
  20-core host with 32 GiB of RAM, these values in
  `$BUILD_DIR/conf/site.conf` worked reliably:

  ```
  BB_NUMBER_THREADS = "6"
  PARALLEL_MAKE = "-j 8"
  ```

### 3.4 Building the image

This guide uses `rity-bringup-image`: a console image with debug and
development tools and the U-Boot environment tools, and without the AI,
multimedia and graphics stacks of `rity-demo-image`. It builds considerably
faster. The feature applies to every image based on it, so you can build
`rity-demo-image` instead if you need its features.

**Host**

```bash
bitbake rity-bringup-image
```

A first build takes several hours, depending on the host. Later builds reuse
the shared-state cache and take minutes, or about an hour when the kernel
must be rebuilt.

### 3.5 Checking the build output

The images are in `$BUILD_DIR/tmp/deploy/images/$MACHINE/`. Check that:

- the flashable image is there, for example
  `rity-bringup-image-genio-510-evk.rootfs.wic.img`;
- the Jailhouse overlay was built:

  **Host**

  ```bash
  ls $BUILD_DIR/tmp/deploy/images/$MACHINE/devicetree/ | grep jailhouse
  ```

  The output is `jailhouse.dtbo`;
- the image contains Jailhouse:

  **Host**

  ```bash
  grep jailhouse $BUILD_DIR/tmp/deploy/images/$MACHINE/rity-bringup-image-$MACHINE.rootfs.manifest
  ```

  The output contains the `jailhouse` package and the
  `kernel-module-jailhouse-...` package.

---

## 4. Flashing the board

### 4.1 Installing the flashing tools

If you have not done so already, install the Genio tools, `adb`, `fastboot`
and the udev rules as described on the
[IoT Yocto Linux tool environment][iot-flash-env] page, and check the host
with:

**Host**

```bash
genio-config
```

### 4.2 Connecting the board

Connect the board as described in [Board connection][iot-connect]: the 12 V
adapter, and a micro-USB cable to **USB0** (`Micro USB D/L`). For the rest of
this guide, also connect **UART1** (CN3201), and optionally **UART0**
(CN3200), to the host.

### 4.3 Flashing with the Jailhouse overlay

> **Caution:** Flashing erases the whole eMMC of the board.

The Jailhouse overlay must be selected when you flash. `genio-flash`
`--load-dtbo` adds an overlay to the image's default list; the defaults stay
selected.

1. Change into the deploy directory:

   **Host**

   ```bash
   cd $BUILD_DIR/tmp/deploy/images/$MACHINE
   ```

2. Check which overlays will be loaded, without flashing:

   **Host**

   ```bash
   genio-flash -i rity-bringup-image --load-dtbo jailhouse.dtbo --dry-run
   ```

   The overlay has the same name on both boards. To see all available
   overlays, run `genio-flash -i rity-bringup-image --list-dtbo`.

3. Flash:

   **Host**

   ```bash
   genio-flash -i rity-bringup-image --load-dtbo jailhouse.dtbo
   ```

4. Put the board into download mode when `genio-flash` waits for it, as
   described in [Flash Image to Board][iot-flash]:
   1. press and hold the **Download** button;
   2. press and release the **RST** button;
   3. keep holding **Download** until `genio-flash` prints `Erasing 'mmc0'`.

   If `genio-flash` reports that board control failed, it could not switch
   the board into download mode by itself. Use the buttons as described.

`genio-flash` writes the image, the bootloaders and the U-Boot environment,
and then reboots the board.

> **Caution:** The overlay list is stored in the U-Boot environment
> (`list_dtbo`). If you later change the overlays, for example to add one,
> keep `jailhouse.dtbo` in the list. Without it, Linux
> uses the hypervisor and inmate memory, and Jailhouse cannot be enabled.

### 4.4 Verifying the image on the board

After the board has booted, check that it is visible to `adb` and open a
shell:

**Host**

```bash
adb devices
adb shell
```

The following checks run on the board.

1. The Jailhouse overlay is selected:

   **Board**

   ```bash
   fw_printenv list_dtbo
   ```

   The list contains `jailhouse.dtbo`.

2. Linux does not use the Jailhouse memory:

   **Board**

   ```bash
   grep "System RAM" /proc/iomem
   ```

   No `System RAM` range may cover the addresses `6ac00000` to `6bafffff`.
   With the overlay, one range ends at `6abfffff` and the next one starts at
   `6bb00000`, for example:

   ```
   61800000-6abfffff : System RAM
   6bb00000-13fffffff : System RAM
   ```

   (The last range ends at `23fffffff` on the Genio 700 EVK.)

3. The Jailhouse driver matches the running kernel, and the cell
   configurations are installed:

   **Board**

   ```bash
   modinfo -n jailhouse
   modinfo -F version jailhouse
   ls /usr/share/jailhouse/cells/
   ```

   The first command prints the path of `jailhouse.ko` below
   `/lib/modules/$(uname -r)/`, the second the release, `v26.1 (0-g<commit>)`,
   and the third lists the eleven cells of your board (see
   [Section 10.2](#102-cells)).

   > **Note:** The driver and the hypervisor's start-up line report the same
   > version. A build at the release tag reports `v26.1 (0-g<commit>)`, with
   > the commit that the tag names: `v26.1 (0-g160aa377)`. Builds of
   > later commits of the branch `scarthgap` report the last tag and the
   > number of commits since it, for example `v26.1 (<n>-g<commit>)`.
   > `jailhouse --version` prints only the version number of the source
   > tree, `Jailhouse management tool 26.1`.

---

## 5. Building Zephyr applications

### 5.1 Installing the host dependencies

Install the Zephyr host dependencies as described in
[Install dependencies][zephyr-gsg-deps] of the Zephyr Getting Started Guide.
On Ubuntu 24.04:

**Host**

```bash
sudo apt install --no-install-recommends git cmake ninja-build gperf ccache dfu-util device-tree-compiler wget python3-dev python3-venv python3-tk xz-utils file make gcc gcc-multilib g++-multilib libsdl2-dev libmagic1
```

Check the versions against the minimums (CMake 3.28, Python 3.12, dtc 1.4.6):

**Host**

```bash
cmake --version
python3 --version
dtc --version
```

### 5.2 Creating the workspace

MediaTek Zephyr Samples is the west manifest repository of the workspace.
One `west init` and `west update` fetch MediaTek Zephyr, the modules it needs
and the samples, at the tags `v26.1` of both
(see [Section 2.2](#22-software-components)).

1. Create the workspace directory and a Python virtual environment, and
   install west:

   **Host**

   ```bash
   mkdir ~/genio-zephyr && cd ~/genio-zephyr
   python3 -m venv .venv
   source .venv/bin/activate
   pip install west
   ```

   Activate the virtual environment (`source .venv/bin/activate`) in every
   new shell before you use west.

2. Initialize and fetch the workspace:

   **Host**

   ```bash
   west init -m https://github.com/mtk-zephyr/samples --mr v26.1 .
   west update
   ```

   To save time and disk space, you can fetch only the latest history:
   `west update --narrow -o=--depth=1`.

3. Export the Zephyr CMake package and install the Python packages Zephyr
   needs:

   **Host**

   ```bash
   west zephyr-export
   west packages pip --install
   ```

The workspace now contains:

```
~/genio-zephyr/
├── .venv/       Python virtual environment
├── zephyr/      MediaTek Zephyr
├── modules/     HALs and modules
└── samples/     MediaTek Zephyr Samples (manifest repository)
```

### 5.3 Installing the Zephyr SDK

Install the Zephyr SDK version that the tree requires (1.0.1, read from
`zephyr/SDK_VERSION`), with only the 64-bit Arm toolchain:

**Host**

```bash
cd ~/genio-zephyr/zephyr
west sdk install --gnu-toolchains aarch64-zephyr-elf
cd ..
```

By default, the SDK is installed in your home directory. Run
`west sdk install --help` for other options.

### 5.4 Board targets

| Board | Single core | Two cores (SMP) |
|---|---|---|
| Genio 510 EVK | `mt8370_genio_510_evk/mt8188/a55` | `mt8370_genio_510_evk/mt8188/a55/smp` |
| Genio 700 EVK | `mt8390_genio_700_evk/mt8188/a55` | `mt8390_genio_700_evk/mt8188/a55/smp` |

- The **single-core** targets build images for one CPU. The same image runs
  on the default Cortex-A55 cell and on the Cortex-A78 cell.
- The **SMP** targets build images for the two-core cells (CPU 2 and 3), and
  with an overlay for both Cortex-A78 cores (see
  [Section 6.5](#65-running-zephyr-on-two-cores-smp)). A single-core image
  also runs in a two-core cell, on its first CPU only; Zephyr routes each
  device interrupt to the CPU that enables it.

### 5.5 Building `hello_world`

From the workspace directory, with the virtual environment active:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55 -d build/hello_world zephyr/samples/hello_world
```

For the Genio 700 EVK, use `-b mt8390_genio_700_evk/mt8188/a55`.

The image to run is `build/hello_world/zephyr/zephyr.bin`.

### 5.6 Building the MediaTek Zephyr Samples

The samples are in `samples/` (see [Section 7](#7-running-the-mediatek-zephyr-samples)).
Build one with `west build`, for example the GPIO loopback:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55 -d build/gpio_loopback samples/gpio/loopback
```

To build all samples for a board in one step, use twister:

**Host**

```bash
west twister --build-only -T samples -p mt8370_genio_510_evk/mt8188/a55 -O build/twister-samples
```

Each image is then in
`build/twister-samples/<board>/zephyr_gnu/samples/<group>/<sample>/<scenario>/zephyr/zephyr.bin`,
where `<board>` is the board target with `/` replaced by `_`, for example
`mt8370_genio_510_evk_mt8188_a55`.

**SMP images.** Build for the SMP target, for example:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55/smp -d build/synchronization zephyr/samples/synchronization
```

**Audio images.** Applications that use the audio front end need the
`mtk-afe` snippet:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55 -S mtk-afe -d build/loopback_dl11_ul8 samples/audio/loopback_dl11_ul8
```

The snippet enables the AFE, selects the eTDM pins and reserves the audio
buffer memory. Without it, the AFE is disabled.

### 5.7 Constraints for Zephyr images

The Genio board targets are prepared for the Jailhouse cells. If you write
your own application, keep in mind:

- **Memory.** The cell gives Zephyr 8 MiB of RAM at address `0x8000`, where
  the image is loaded and started. The image and all its memory must fit
  into this window.
- **Devices.** Zephyr may use only the devices its cell grants (see
  [Section 10.3](#103-resources-of-the-zephyr-cells)). Access to any other
  device either has no effect or stops the cell.
- **GPIO.** The board devicetree leaves the GPIO banks disabled, because the
  pins Zephyr may use depend on the cell. An application that uses GPIO 38
  and 40 enables them in its own devicetree overlay; copy the overlays of
  `samples/gpio/loopback/boards/`.
- **Multi-core.** CPUs are started with PSCI `CPU_ON` through the `smc`
  conduit. The SMP board targets are set up for this.

---

## 6. Running Zephyr under Jailhouse

### 6.1 Opening the Zephyr console (UART1)

Zephyr prints to **UART1** (connector CN3201) at **115200 baud, 8N1**, without
flow control.

1. Find the serial device of UART1. With several USB-to-UART bridges
   connected, list them by ID:

   **Host**

   ```bash
   ls -l /dev/serial/by-id/
   ```

   If you are not sure which one is UART1, unplug the CN3201 cable, list the
   devices, plug it in again and see which device appears.

2. Open the console, replacing `/dev/ttyUSB0` with the UART1 device:

   **Host**

   ```bash
   picocom -b 115200 /dev/ttyUSB0
   ```

   Exit `picocom` with `Ctrl+A`, then `Ctrl+X`.

Keep the console open while you run Zephyr. Only one program may read the
serial port at a time; if two programs read it, each receives only part of
the output.

The Linux console is on UART0, at **921600 baud**. The
hypervisor prints its messages there too, and to its own console buffer
(see [Section 6.7](#67-monitoring)).

> **Caution:** Linux has a driver for UART1, `/dev/ttyS1` on the board. Do
> not open `ttyS1` from Linux, for example with `stty`, `echo` or a login
> prompt: Linux then leaves UART1 with its DMA and high-speed mode set until
> the next boot. Zephyr images built from MediaTek Zephyr `v26.1`
> (see [Section 2.2](#22-software-components)) reset UART1's state when they
> start, so a Zephyr cell still works. Older Zephyr images then
> receive nothing on UART1, and other inmates such as `uart-demo` print
> unreadable characters; reboot the board before you run them.

### 6.2 Enabling Jailhouse

Open a shell on the board with `adb shell`, and run:

**Board**

```bash
modprobe jailhouse
jailhouse enable /usr/share/jailhouse/cells/$(uname -n).cell
```

`$(uname -n)` is the board's hostname, `genio-510-evk` or `genio-700-evk`,
which is also the name of its root cell configuration.

Check that Jailhouse is running:

**Board**

```bash
jailhouse cell list
```

```
ID      Name                    State             Assigned CPUs           Failed CPUs
0       genio-510-evk           running           0-5
```

The kernel log contains `The Jailhouse is opening.`, and the hypervisor
console shows the hypervisor start-up:

**Board**

```bash
jailhouse console
```

```
Initializing Jailhouse hypervisor v26.1 (0-g<commit>) on CPU <n>
...
Initializing unit: mt8188_clk
Initializing unit: mt8188_eint
Initializing unit: mt8188_gpio
Initializing unit: mt8188_wdt
...
Activating hypervisor
```

At the release tag, the first line reads `v26.1 (0-g160aa377)` (see
[Section 4.4](#44-verifying-the-image-on-the-board)).

> **Note:** Enable Jailhouse once after each boot. `jailhouse cell list`
> prints nothing, and succeeds, when Jailhouse is not enabled.

### 6.3 Running a Zephyr image

1. Copy the image to the board:

   **Host**

   ```bash
   adb push build/hello_world/zephyr/zephyr.bin /root/zephyr.bin
   ```

2. Create the cell, load the image and start it:

   **Board**

   ```bash
   jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-zephyr.cell
   jailhouse cell load zephyr /root/zephyr.bin -a 0x8000
   jailhouse cell start zephyr
   ```

   - `cell create` takes CPU 3, the cell's memory and its devices away from
     Linux. Each cell is named after its file without the board prefix:
     this one is `zephyr`, the Cortex-A78 cell `zephyr-a78`, and so on (see
     [Section 10.2](#102-cells)). The other commands name the cell.
   - `cell load` copies the image into the cell's memory. The address
     `-a 0x8000` is required: it is where the cell starts executing.
   - `cell start` starts the cell's CPU.

3. The Zephyr console shows:

   ```
   *** Booting Zephyr OS build <version> ***
   Hello World! mt8370_genio_510_evk/mt8188/a55
   ```

4. Check the cell state:

   **Board**

   ```bash
   jailhouse cell list
   ```

   ```
   ID      Name                    State             Assigned CPUs           Failed CPUs
   0       genio-510-evk           running           0-2,4-5
   1       zephyr                  running           3
   ```

   While the cell exists, Linux does not use its CPU:
   `cat /sys/devices/system/cpu/online` prints `0-2,4-5` on the Genio 510 EVK.

**Helper script.** MediaTek Zephyr Samples contains
`samples/tools/genio-inmate.sh`, which runs on the board. It loads the driver,
enables Jailhouse if needed, replaces any existing Zephyr cell, and then
creates, loads and starts the cell; it reads the cell's name from the cell
file. Its optional second argument selects
another cell:

**Host**

```bash
adb push samples/tools/genio-inmate.sh /root/genio-inmate.sh
adb shell 'sh /root/genio-inmate.sh /root/zephyr.bin'
adb shell 'sh /root/genio-inmate.sh /root/zephyr.bin genio-510-evk-zephyr-a78.cell'
```

### 6.4 Choosing a cell

The cell decides which CPUs and devices Zephyr gets. All Zephyr cells load
the image at `0x8000` into the same 8 MiB window and use UART1, so only one
of them can exist at a time.

| Cell configuration (`/usr/share/jailhouse/cells/`) | CPUs on Genio 510 EVK | CPUs on Genio 700 EVK | Use for |
|---|---|---|---|
| `genio-<board>-evk-zephyr.cell` | 3 (Cortex-A55) | 3 (Cortex-A55) | Default: single-core images |
| `genio-<board>-evk-zephyr-a78.cell` | 5 (Cortex-A78) | 7 (Cortex-A78) | Single-core images on a Cortex-A78 |
| `genio-<board>-evk-zephyr-smp.cell` | 2 and 3 (Cortex-A55) | 2 and 3 (Cortex-A55) | SMP images |
| `genio-<board>-evk-zephyr-a78-smp.cell` | 4 and 5 (Cortex-A78) | 6 and 7 (Cortex-A78) | SMP images on both Cortex-A78 cores (see [Section 6.5](#65-running-zephyr-on-two-cores-smp)) |
| `genio-<board>-evk-zephyr-afe.cell` | 3 | 3 | Audio images |
| `genio-<board>-evk-zephyr-afe-a78.cell` | 5 | 7 | Audio images on a Cortex-A78 |
| `genio-<board>-evk-zephyr-afe-smp.cell` | 2 and 3 | 2 and 3 | Audio images on two cores |
| `genio-<board>-evk-zephyr-afe-a78-smp.cell` | 4 and 5 | 6 and 7 | Audio images on both Cortex-A78 cores |
| `genio-<board>-evk-zephyr-rpmsg.cell` | 3 | 3 | Images that exchange RPMsg messages with Linux (see [Section 7.4](#74-rpmsg-with-linux)) |

`<board>` is `510` or `700`. The `-afe` cells grant the same resources as
their counterparts, plus the AFE with the clocks it programs and its DMA
memory, all shared with Linux, the eTDM pins, the audio SiP call, and the
audio reset through its watchdog (see
[Section 10.3](#103-resources-of-the-zephyr-cells)).

> **Caution:** The two kinds of Zephyr cell are not isolated in the same
> way. A cell without the audio front end (`-zephyr`, `-zephyr-a78`,
> `-zephyr-smp`, `-zephyr-a78-smp`, `-zephyr-rpmsg`) can reach only the
> memory, devices and register fields that it is granted. An AFE cell
> (`-zephyr-afe`, `-zephyr-afe-a78`, `-zephyr-afe-smp`,
> `-zephyr-afe-a78-smp`) shares audio and clock hardware with Linux that
> Jailhouse does not yet mediate. A fault in the cell's software, or an
> attacker who controls it, can read and write memory outside the cell,
> including that of Linux and of the hypervisor, and can stop or disturb
> the whole system. Treat an AFE cell as part of Linux: run in it only
> software that you trust as much as Linux, and use a cell without the
> audio front end where Zephyr must be isolated from Linux.

To use a different cell, destroy the current one first (see
[Section 6.8](#68-stopping-and-restarting-a-cell)), then create the new one:

**Board**

```bash
jailhouse cell destroy zephyr
jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-zephyr-a78.cell
jailhouse cell load zephyr-a78 /root/zephyr.bin -a 0x8000
jailhouse cell start zephyr-a78
```

**CPU frequency.** Linux sets the clocks of both CPU clusters, the
Cortex-A55 cluster and the Cortex-A78 cluster, through cpufreq and thermal
management. Jailhouse does not partition these clocks, so Zephyr runs at the
frequency that Linux selects for the cluster of its CPUs. The image's default
governor, `schedutil`, selects that frequency from the load on the cluster's
Linux CPUs: when Linux is idle, the cluster slows down, and Zephyr with it.

For latency and timing measurements, select the `performance` governor for
both clusters:

**Board**

```bash
for p in /sys/devices/system/cpu/cpufreq/policy*; do
    echo performance > $p/scaling_governor
done
cat /sys/devices/system/cpu/cpufreq/policy*/scaling_cur_freq
```

The last command shows the frequency of each cluster, in kHz. The setting
does not persist across a reboot; write `schedutil` to return to the default.
Thermal management can still lower the frequency when the SoC is hot.

A cell on the Cortex-A55 cluster always runs at the clock that Linux selects
for that cluster, because Linux keeps CPU 0. A cell that takes both
Cortex-A78 cores, `-zephyr-a78-smp` or `-zephyr-afe-a78-smp`, is different:
it freezes the A78 clock at the operating point in force when the last A78 left Linux.
That is about 650 MHz if the cluster was idle under `schedutil`, and the
maximum under `performance`: 2.0 GHz on the Genio 510 EVK, 2.2 GHz on the
Genio 700 EVK. Select the governor before you create such a cell; while it
exists, Linux can neither change nor throttle the A78 clock.

### 6.5 Running Zephyr on two cores (SMP)

Build the image for the SMP target (see [Section 5.6](#56-building-the-mediatek-zephyr-samples))
and run it in the `-zephyr-smp` cell:

**Board**

```bash
jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-zephyr-smp.cell
jailhouse cell load zephyr-smp /root/zephyr.bin -a 0x8000
jailhouse cell start zephyr-smp
```

Jailhouse starts CPU 2; Zephyr then starts CPU 3 itself with PSCI `CPU_ON`.
The console shows, for example with `samples/synchronization`:

```
*** Booting Zephyr OS build <version> ***
Secondary CPU core 1 (MPID:0x300) is up
thread_a: Hello World from cpu 0 on mt8370_genio_510_evk!
thread_b: Hello World from cpu 1 on mt8370_genio_510_evk!
```

> **Caution:** Run SMP images only in the `-zephyr-smp` and
> `-zephyr-afe-smp` cells, and SMP images built for both Cortex-A78 cores
> only in the `-zephyr-a78-smp` and `-zephyr-afe-a78-smp` cells. In any other
> cell the image fails while the cell
> stays `running`, and the hypervisor console shows no error. In a
> `-zephyr-a78` cell it stops before its console starts and prints nothing.
> In a one-core cell such as `-zephyr` it panics after
> `Failed to boot secondary CPU core 1 (MPID:0x200)`. See
> [Section 9](#9-troubleshooting).

**On both Cortex-A78 cores.** The `-zephyr-a78-smp` and `-zephyr-afe-a78-smp`
cells are `-zephyr-smp` and `-zephyr-afe-smp` on both Cortex-A78 cores: CPU 4
and 5 on the Genio 510 EVK, CPU 6 and 7 on the Genio 700 EVK, MPIDR `0x600`
and `0x700` on both (see [Section 10.4](#104-cpu-and-mpidr-map)). Their image
is built for the SMP target with a devicetree overlay that enables these two
cores instead of CPU 2 and 3. Save it in the workspace as `a78-smp.overlay`:

```
&cpu2 {
	status = "disabled";
};

&cpu3 {
	status = "disabled";
};

&cpu6 {
	status = "okay";
};

&cpu7 {
	status = "okay";
};
```

Build with the overlay, for example `samples/synchronization`:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55/smp -d build/sync-a78 zephyr/samples/synchronization -- -DEXTRA_DTC_OVERLAY_FILE=$PWD/a78-smp.overlay
```

For the Genio 700 EVK, use `-b mt8390_genio_700_evk/mt8188/a55/smp`. Select
the CPU frequency governor first (see [Section 6.4](#64-choosing-a-cell)),
then run the image in the `-zephyr-a78-smp` cell:

**Board**

```bash
jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-zephyr-a78-smp.cell
jailhouse cell load zephyr-a78-smp /root/zephyr.bin -a 0x8000
jailhouse cell start zephyr-a78-smp
```

Jailhouse starts the first Cortex-A78 core, and Zephyr starts the second one
with PSCI `CPU_ON`. Audio images built this way, with the `mtk-afe` snippet,
run in the `-zephyr-afe-a78-smp` cell.

### 6.6 Running Zephyr on a Cortex-A78

Single-core images run unchanged on the Cortex-A78; use the `-zephyr-a78`
cell (CPU 5 on the Genio 510 EVK, CPU 7 on the Genio 700 EVK).

> **Note:** As in the Cortex-A55 cells, Linux sets the clock: Zephyr runs
> at the frequency that Linux selects for the Cortex-A78 cluster (see
> [Section 6.4](#64-choosing-a-cell)). Select the `performance` governor
> before you compare the two core types.

### 6.7 Monitoring

**Cell state.** `jailhouse cell list` shows each cell and its state:

| State | Meaning |
|---|---|
| `running` | The cell's CPUs execute the cell. |
| `running/locked` | Running, and the cell has locked the configuration: no cells can be created or destroyed until it unlocks it. |
| `shut down` | The cell exists but does not run, for example after `cell shutdown` or before `cell start`. |
| `failed` | The hypervisor stopped the cell: after an access to memory or a device that the cell does not own, a watchdog expiry, a reset request of the cell (`SWRST`, PSCI `SYSTEM_RESET` or `SYSTEM_RESET2`), or a message that the cell did not answer (see [Chapter 8](#8-a-watchdog-for-the-cells)). The stopped CPUs are listed under `Failed CPUs`. |

**Hypervisor console.** The hypervisor reports cell changes and errors in its
console buffer:

**Board**

```bash
jailhouse console        # print the buffer
jailhouse console -f     # print the buffer, then follow new messages (Ctrl+C to stop)
```

Typical messages are `Created cell "zephyr"`, `Started cell "zephyr"` and
`Closing cell "zephyr"`. If a cell fails, the console shows the reason, for
example `Unhandled data read at 0x<address>(4)`. The same messages appear on
UART0.

**Statistics.** `jailhouse cell stats` shows how often the cell's CPUs left
to the hypervisor (VM exits), per reason and per CPU. It needs a terminal, so
start it from an interactive `adb shell`, or with `adb shell -t`:

**Host**

```bash
adb shell -t jailhouse cell stats zephyr
```

If it reports that it cannot find the terminal, set a terminal type that
the board knows, for example `TERM=xterm jailhouse cell stats zephyr`. Press
`c` to switch between the CPUs, `a` to show all CPUs, and `q` to quit. The counters are also available in sysfs, below
`/sys/devices/jailhouse/cells/<id>/statistics/`.

**Linux side.** Messages of the Jailhouse driver, such as
`Created Jailhouse cell "zephyr"`, are in the kernel log (`dmesg`).

### 6.8 Stopping and restarting a cell

| Command (on the board) | Effect |
|---|---|
| `jailhouse cell shutdown <name>` | Stops the cell. Its CPUs, memory and devices stay assigned to it. |
| `jailhouse cell load <name> <image> -a 0x8000` | Loads a (new) image into the stopped cell. |
| `jailhouse cell start <name>` | Starts the cell again. |
| `jailhouse cell destroy <name>` | Stops the cell and returns its CPUs, memory and devices to Linux. |

For a quick edit-build-run cycle, rebuild on the host, push the image, and
reload it into the same cell:

**Host**

```bash
west build -d build/hello_world
adb push build/hello_world/zephyr/zephyr.bin /root/zephyr.bin
adb shell 'jailhouse cell shutdown zephyr && jailhouse cell load zephyr /root/zephyr.bin -a 0x8000 && jailhouse cell start zephyr'
```

The cell then runs the new image. (Before MediaTek Jailhouse v26.1, the Genio
700 EVK could run the previous image from its CPU's instruction cache.)

With MediaTek Jailhouse `v26.1`, when the image uses pin interrupts (EINTs),
destroy and create the cell instead of reloading it in place; otherwise Linux
may receive none of its own pin interrupts until the cell is started again or
destroyed. Likewise, after such a cell has failed because one of its CPUs
faulted, destroy it or let the restart daemon restart it (see
[Section 8.4](#84-restarting-failed-cells)); until then, Linux may receive
none of its own pin interrupts.

### 6.9 Disabling Jailhouse

**Board**

```bash
jailhouse disable
```

`jailhouse disable` first destroys all cells other than the root cell. Linux
then runs on as before, with all CPUs, and the kernel log contains
`The Jailhouse was closed.`

All CPUs of the root cell must be online in Linux. If you have taken a CPU
offline yourself (for example with `/sys/devices/system/cpu/cpu<n>/online`),
bring it online first; otherwise `jailhouse disable` fails with
`Device or resource busy`.

### 6.10 Optional: checking a cell with the uart-demo inmate

The Jailhouse `uart-demo` inmate is a small bare-metal program that prints a
counter to UART1. It is useful to check the hypervisor and the console
connection independently of Zephyr.

1. Set the UART1 console on the host to **38400 baud**:

   **Host**

   ```bash
   picocom -b 38400 /dev/ttyUSB0
   ```

2. If a Zephyr cell has run since the board booted, reset UART1's
   MediaTek-specific high-speed register (`HIGHS`) to 0, with no cell running
   on UART1. Zephyr leaves it set, and `uart-demo` programs its own clock and
   baud rate, but not this register. After a fresh boot, skip this step:

   **Board**

   ```bash
   devmem2 0x11001224 w 0
   ```

3. Run the demo (Jailhouse must be enabled, and no Zephyr cell may exist):

   **Board**

   ```bash
   jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-uart-demo.cell
   jailhouse cell load uart-demo /usr/share/jailhouse/inmates/uart-demo.bin
   jailhouse cell start uart-demo
   ```

   The console shows `Hello 1 from cell!`, `Hello 2 from cell!`, and so on.
   If it shows unreadable characters, the reset of step 2 did not take: it
   works only while UART1's clock is on, which a Zephyr run leaves on and
   Linux switches off again when it uses `ttyS1`. Destroy the demo cell, run
   a Zephyr cell once and destroy it, and repeat steps 2 and 3; if `ttyS1` was
   opened, reboot the board first.

4. Destroy the demo cell:

   **Board**

   ```bash
   jailhouse cell destroy uart-demo
   ```

Set the console back to 115200 baud before you run Zephyr again.

---

## 7. Running the MediaTek Zephyr Samples

The `samples/` repository contains applications that test the drivers of
MediaTek Zephyr and print their own verdict. Each sample has a README with its
exact expected output.

| Sample | Checks | Needs |
|---|---|---|
| `system/boot_and_timer` | Boot, board identity, timer frequency and accuracy | Host script |
| `system/memory_window` | The cell grants the memory the image expects | — |
| `uart/rx_interrupt` | Interrupt-driven UART reception under load | Host script |
| `uart/reconfigure` | `uart_configure()` changes the baud rate on the wire | Host script |
| `gpio/loopback` | GPIO output and input, and all EINT trigger modes | One wire |
| `audio/...` | Audio front end: playback, capture and eTDM loopbacks | AFE cell, wires (loopbacks) |
| `watchdog/expiry` | The cell's watchdog ends the cell when it is no longer fed | `-S mtk-wdt` (see [Chapter 8](#8-a-watchdog-for-the-cells)) |
| `rpmsg` | RPMsg messages between Linux and Zephyr | The `-zephyr-rpmsg` cell (see [Section 7.4](#74-rpmsg-with-linux)) |

### 7.1 Samples with a host script

Three samples check properties that cannot be observed from the board, and
come with a host-side Python script in the sample's `host/` directory. The
scripts need `pyserial` (`pip install pyserial`) and open the UART1 port
themselves:

1. Close any other program that reads UART1, such as `picocom`.
2. Start the host script as described in the sample's README.
3. Then start the cell with the sample image.

### 7.2 GPIO loopback wiring

`gpio/loopback` uses GPIO 38 and GPIO 40, which are on the 40-pin header:

| SoC GPIO | Header pin |
|---|---|
| GPIO 38 | 22 |
| GPIO 40 | 18 |

Connect header pin 18 and header pin 22 with a wire.

> **Caution:** Do not use a jumper block. Pin 20, between pins 18 and 22, is
> a ground pin; a jumper on 18-20 or 20-22 connects a GPIO to ground.

### 7.3 Audio samples

The audio samples use the audio front end (AFE) and the eTDM ports. They need
all of the following. Most of these prerequisites fail silently when they are
missing: the driver still reports success, but no audio moves.

1. **Build with the `mtk-afe` snippet** (see [Section 5.6](#56-building-the-mediatek-zephyr-samples)).
2. **Use an AFE cell**, for example `genio-<board>-evk-zephyr-afe.cell`. The
   ordinary Zephyr cells do not grant the AFE; under them, the cell fails at
   the first AFE access. The AFE cells also own the eTDM pins, so the Zephyr
   application configures their pin function itself.
3. **Keep the audio power domain on.** It is off after boot, and only Linux
   can switch it on. Before you start the cell:

   **Board**

   ```bash
   echo on > /sys/devices/platform/soc/10b10000.afe/power/control
   ```

4. **Wire the loopbacks** that a sample needs (see the sample's README).
   The eTDM signals are on these SoC pins:

   | Port | Signals | SoC pins |
   |---|---|---|
   | eTDM_IN1 | MCK, BCK, LRCK, DI | 125, 126, 127, 128 |
   | eTDM_IN2 | MCK, BCK, WS, D0 | 107, 108, 109, 110 |
   | eTDM_OUT1 | MCK, BCK, WS, D0 | 4, 5, 6, 11 |
   | eTDM_OUT2 | MCK, BCK, WS, D0 | 114, 115, 116, 117 |

   For example, `loopback_dl11_ul8` connects eTDM_OUT1 to eTDM_IN1: pin 5 to
   126, pin 6 to 127, and pin 11 to 128.

After an AFE cell has run, restart the board before you use Linux's audio
through the audio front end again (see
[Section 10.7](#107-known-limitations)).

Do not use the eTDM ports from Linux while an AFE cell runs: the AFE cells
share the audio front end with Linux. While an AFE cell exists, Linux cannot
reset the audio subsystem: the hypervisor keeps the cell's value of the audio
reset. The cell itself may reset only the audio subsystem; a write to
another reset is ignored, and the hypervisor console reports it once
(`WDT: cell "<name>" may not reset subsystems <bits>, ignored`).

The audio samples map the DMA buffers non-cacheable. That keeps them simple,
but it makes their per-period handler about 20 times slower on a Cortex-A55,
and about 6 times slower on a Cortex-A78, than cacheable buffers with an
explicit clean of each playback period and invalidate of each capture
period. Measured on the Genio 510 EVK at 2.0 GHz, the longest handler per
5 ms tick took 1000 µs against 52 µs on an A55, and 96 µs against 17 µs on
an A78. A production driver should map the buffers cacheable.

With MediaTek Zephyr `v26.1`, give the audio driver buffers whose address
and size are multiples of 64 bytes, as the samples do. With other buffers,
each time a stream wraps around its buffer, a capture can write up to 48 bytes
past the buffer's end, and a playback can play up to 48 bytes from past it.

### 7.4 RPMsg with Linux

The `-zephyr-rpmsg` cells connect Zephyr and Linux through shared memory, for
RPMsg messages. The root cell has a virtual PCI device, an ivshmem device,
whose 1 MiB of shared memory at `0x6ba00000` both cells map; each side
signals the other through the device's interrupt (see
[Section 10.3](#103-resources-of-the-zephyr-cells)). On Linux, the
`mtk-jh-rproc` driver binds to the device as a remote processor. It handles
only the messages: Jailhouse, not the driver, loads and starts Zephyr.

The RPMsg sample of MediaTek Zephyr Samples, `samples/rpmsg`, shows the
connection.
It has two parts:

- a Zephyr application, `samples/rpmsg/zephyr`: the RPMsg remote. It uses OpenAMP
  over the shared memory, announces an `rpmsg-raw` endpoint and answers each
  message;
- a Linux tool, `samples/rpmsg/linux`: `rpmsg-test` attaches Linux to the remote
  processor and exchanges messages with Zephyr through `/dev/rpmsg<m>`.

Linux needs nothing beyond the image of [Section 3](#3-building-the-linux-image-with-jailhouse): with the `jailhouse`
feature, the image has the `mtk-jh-rproc` driver and the RPMsg character
devices, as modules that load by themselves: the driver when Jailhouse is
enabled, the character devices when the RPMsg channel comes up.

1. **Build the Zephyr application** in the Zephyr workspace (see
   [Section 5.6](#56-building-the-mediatek-zephyr-samples)):

   **Host**

   ```bash
   west build -p -b mt8370_genio_510_evk/mt8188/a55 -d build/rpmsg samples/rpmsg/zephyr
   ```

   For the Genio 700 EVK, use `mt8390_genio_700_evk/mt8188/a55`. The
   application's board overlays describe the virtual PCI host and the
   ivshmem device of the cell; `west` selects them by the board name.

2. **Build the Linux tool** with Ubuntu's cross compiler
   (`sudo apt install gcc-aarch64-linux-gnu`). One binary serves both boards:

   **Host**

   ```bash
   make -C samples/rpmsg/linux
   ```

   The tool is `samples/rpmsg/linux/build/rpmsg-test`. The compiler prints
   one warning, `unused variable 'id'`, which is harmless.

3. **Copy both to the board:**

   **Host**

   ```bash
   adb push build/rpmsg/zephyr/zephyr.bin /root/rpmsg-zephyr.bin
   adb push samples/rpmsg/linux/build/rpmsg-test /root/rpmsg-test
   adb shell chmod +x /root/rpmsg-test
   ```

4. **Find the remote processor.** After `jailhouse enable`, Linux has the
   ivshmem device and a remote processor for it, named `0001:00:00.0`. Keep
   its number in `n`:

   **Board**

   ```bash
   lspci
   n=$(grep -l 0001:00:00.0 /sys/class/remoteproc/*/name |
       sed 's|.*/remoteproc\([0-9]*\)/name|\1|')
   cat /sys/class/remoteproc/remoteproc$n/state
   ```

   ```
   0001:00:00.0 Unassigned class [ff00]: Siemens AG Device [110a:4106]
   detached
   ```

   The number `n` depends on the other remote processors of the image, for
   example the system companion processor (`scp`), and on their order at
   boot; it can differ between boards and between image versions. Always
   find it by the name `0001:00:00.0`, as above, and run the following steps
   in the same shell, or set `n` again.

5. **Start Zephyr in the `-zephyr-rpmsg` cell:**

   **Board**

   ```bash
   jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-zephyr-rpmsg.cell
   jailhouse cell load zephyr-rpmsg /root/rpmsg-zephyr.bin -a 0x8000
   jailhouse cell start zephyr-rpmsg
   ```

   The hypervisor console shows `Shared memory connection established, peer
   cells:` followed by `"genio-<board>-evk"`. On UART1, Zephyr waits for
   Linux:

   ```
   *** Booting Zephyr OS build <version> ***
   ...
   [INFO]  Setting resource table
   [INFO]  Awaiting VIRTIO config ready ...
   ```

6. **Exchange messages.** Run the tool with the number of the remote
   processor. It attaches Linux to Zephyr, then sends a message about every
   2 seconds until you stop it with Ctrl+C:

   **Board**

   ```bash
   /root/rpmsg-test -p $n
   ```

   ```
   ...
   [INFO]  remoteproc device path='/sys/class/remoteproc/remoteproc<n>/state'
   ...
   [INFO]  rpmsg device path='/dev/rpmsg0'
   ...
   [INFO]  send_message  Size: 21
   [INFO]  RPMSG RX  len: 22  msg: 'Hello from Zephyr!  1'
   [INFO]  send_message  Size: 21
   [INFO]  RPMSG RX  len: 22  msg: 'Hello from Zephyr!  2'
   ```

   UART1 shows the other side:

   ```
   [INFO]  VIRTIO config is ready ...
   ...
   [INFO]  Created endpoint for service 'rpmsg-raw'
   [INFO]  RPMSG RX  len: 21  msg: 'Hello from Linux!  1'
   [INFO]  Endpoint for service 'rpmsg-raw' is connected
   [INFO]  send_message  Size: 22
   ```

   The remote processor is now `attached`, and `/dev/rpmsg0` and
   `/dev/rpmsg_ctrl0` exist. The kernel log shows
   `remote processor 0001:00:00.0 is now attached` and
   `creating channel rpmsg-raw`. It also shows `Allocated carveout doesn't
   fit device address request` twice on each attach; the messages pass
   regardless.

7. **Stop: detach Linux, check that it is detached, then destroy the cell:**

   **Board**

   ```bash
   echo detach > /sys/class/remoteproc/remoteproc$n/state
   cat /sys/class/remoteproc/remoteproc$n/state
   ```

   Linux reports `detached; the inmate is still running`, and `/dev/rpmsg0`
   goes away. When the state reads `detached`, destroy the cell; if it
   still reads `attached`, write `detach` again first:

   **Board**

   ```bash
   jailhouse cell destroy zephyr-rpmsg
   ```

   The ivshmem device stays in Linux until `jailhouse disable`. The cell
   restart daemon detaches Linux by itself before it restarts the cell (see
   [Section 8.4](#84-restarting-failed-cells)).

> **Caution:** Detach before you destroy the cell, and run `rpmsg-test` once
> per attach. The driver does not support `stop` (`Invalid argument`). If
> the cell is destroyed first, the remote processor stays `attached` with a
> stale `/dev/rpmsg0`, and each further run of `rpmsg-test` adds another
> attach: the next Zephyr waits at `Awaiting VIRTIO config ready` and Linux
> logs `msg received with no recipient`. To recover, write `detach` once
> for each attach, until the state reads `detached`.

---

## 8. A watchdog for the cells

Each Zephyr cell has a watchdog of its own, and Linux can restart a cell that
fails. This chapter explains how the watchdogs work, how to build Zephyr
images that use them, and how to restart failed cells automatically.

### 8.1 How the watchdogs work

- **Linux keeps the hardware watchdog.** The MT8188 has one watchdog, in the
  top reset generation unit (TOPRGU) at `0x10007000`. It stays with Linux: on
  the IoT Yocto image, systemd feeds it, with a timeout of 31 s. If Linux
  hangs, the hardware watchdog resets the whole SoC, cells included, as
  without Jailhouse.
- **Each Zephyr cell has its own.** Every Zephyr cell has a watchdog at the
  same address, with the registers of the TOPRGU, so a Zephyr watchdog driver
  works the same in a cell as on bare metal. Its timeout is 2 to 31 s, in
  steps of 1/64 s.
- **An expiry stops only its cell.** When a cell misses its deadline,
  Jailhouse stops that cell, and only that cell. The cell's state becomes
  `failed`, and the hypervisor console shows:

  ```
  WDT: cell "zephyr" missed its deadline, detected 23 ms late
  Cell "zephyr" failed: watchdog timeout
  ```

  Linux and the other cells keep running. The failed cell keeps its CPUs,
  memory and devices until it is destroyed or restarted.
- **A reset restarts only its cell.** A cell that writes the chip reset
  (`SWRST`), or calls PSCI `SYSTEM_RESET` or the warm `SYSTEM_RESET2`, fails
  in the same way, with `chip reset requested` or `system reset requested`
  as the reason; the SoC is not reset. In Zephyr, `sys_reboot()`, cold or
  warm, therefore ends the cell, and the restart daemon starts it again (see
  [Section 8.4](#84-restarting-failed-cells)). `PSCI_FEATURES` reports both
  calls for a cell with a watchdog; a cell without one, such as the
  `uart-demo` cell, gets `NOT_SUPPORTED` from both.
- **A restarted cell learns why.** The watchdog's status register `STA`
  reads bit 31 after an expiry, bit 30 after a reset, and 0 otherwise. The
  value holds until the cell starts again, also when the cell was destroyed
  and created again. In Zephyr, `hwinfo_get_reset_cause()` reports
  `RESET_WATCHDOG`, `RESET_SOFTWARE`, or `RESET_POR` on the cell's first start.
- **The deadlines are checked on a tick.** The Jailhouse driver gives the
  hypervisor a tick every 100 ms, on which it checks the deadlines. An
  expiry is therefore detected at most one tick late.

### 8.2 Building Zephyr images with the watchdog

The watchdog is off in Zephyr images by default. The `mtk-wdt` snippet turns
on the watchdog node, behind the `watchdog0` alias, and its driver:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55 -S mtk-wdt -d build/<app> <app>
```

The application uses Zephyr's watchdog API (`wdt_install_timeout()`,
`wdt_setup()`, `wdt_feed()`) with one channel and a timeout of 2 to 31 s. An
expiry resets the cell; the watchdog raises no interrupt before, so a
timeout cannot have a callback: the driver accepts only `WDT_FLAG_RESET_SOC`
without a callback and returns `-ENOTSUP` otherwise. `sys_reboot()` resets
through PSCI, so an application that reboots needs `CONFIG_PM_CPU_OPS=y`. With `CONFIG_HWINFO=y`,
`hwinfo_get_reset_cause()` reports why the cell restarted. Zephyr's task
watchdog (`CONFIG_TASK_WDT`) can use the watchdog as its hardware fallback
(`CONFIG_TASK_WDT_HW_FALLBACK`); the board files of the `task_wdt` sample
show the settings.

> **Caution:** Run images built with `mtk-wdt` only in the cells of MediaTek
> Jailhouse v26.1. The cells of 1.0 have no watchdog of their own: the plain
> cells stop such an image at its first watchdog access, and the AFE cells
> give it the hardware watchdog of Linux, which the image then reprograms, so
> that an expiry resets the whole SoC.

### 8.3 Trying the watchdog

**The expiry sample.** `samples/watchdog/expiry` arms a 5 s watchdog, feeds
it ten times at 1 s intervals, then stops feeding and prints `alive` every
250 ms until the watchdog ends the cell:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55 -S mtk-wdt -d build/expiry samples/watchdog/expiry
adb push build/expiry/zephyr/zephyr.bin /root/expiry.bin
```

**Board**

```bash
jailhouse cell create /usr/share/jailhouse/cells/$(uname -n)-zephyr.cell
jailhouse cell load zephyr /root/expiry.bin -a 0x8000
jailhouse cell start zephyr
```

UART1 shows:

```
WDTEXPIRY armed for 5000 ms, counter at 13000000 Hz
WDTEXPIRY kick 1: 1000 ms since the arm, cycle <n>
...
WDTEXPIRY kick 10: 10000 ms since the arm, cycle <n>
WDTEXPIRY stopped kicking; the watchdog is due at 15005 ms
WDTEXPIRY alive: 10255 ms since the arm, cycle <n>
...
WDTEXPIRY alive: 15005 ms since the arm, cycle <n>
```

The output stops at about 15 s. Then `jailhouse console` shows the `WDT:`
message of [Section 8.1](#81-how-the-watchdogs-work), and
`jailhouse cell list` shows the cell `failed`. Destroy it with
`jailhouse cell destroy zephyr`, or let the restart daemon restart it.

**The task watchdog sample.** Zephyr's `samples/subsys/task_wdt` uses the
cell's watchdog as the hardware fallback of its task watchdog. Its control
thread gets stuck on purpose, and the task watchdog's callback then reboots,
which ends the cell:

**Host**

```bash
west build -p -b mt8370_genio_510_evk/mt8188/a55 -S mtk-wdt -d build/task_wdt zephyr/samples/subsys/task_wdt
```

UART1 shows:

```
Task watchdog sample application.
Main thread still alive...
Control thread started.
Main thread still alive...
Control thread getting stuck...
Task watchdog channel 1 callback, thread: control
Resetting device...
```

The hypervisor console then shows `Cell "zephyr" failed: system reset
requested`.

### 8.4 Restarting failed cells

The restart daemon, `jailhouse-cell-restartd`, restarts the cells that fail:
after a watchdog expiry, a reset request, a fault, or a message that the cell
did not answer. The image installs it in `/usr/libexec/jailhouse/` with the
systemd unit `jailhouse-cell-restartd.service`, and enables the unit. The
unit starts only when its configuration file exists, so writing that file is
the one step needed.

1. Create `/etc/jailhouse/cell-restart.conf`, owned by root and writable
   only by root. Each section names a cell by its name and gives its
   configuration file and its image; use your board's files and the paths of
   your images:

   ```
   [DEFAULT]
   restart_limit = 5
   restart_window = 300

   [zephyr]
   config = /usr/share/jailhouse/cells/genio-510-evk-zephyr.cell
   image = /root/zephyr.bin 0x8000

   [zephyr-rpmsg]
   config = /usr/share/jailhouse/cells/genio-510-evk-zephyr-rpmsg.cell
   image = /root/rpmsg-zephyr.bin 0x8000
   remoteproc = 0001:00:00.0
   ```

   | Key | Meaning |
   |---|---|
   | `config` | The cell's configuration file |
   | `image` | The image and its load address; one line per image |
   | `remoteproc` | The remote processor to detach before the cell is destroyed, until its state reads `detached`; the RPMsg cell needs it (see [Section 7.4](#74-rpmsg-with-linux)) |
   | `before`, `after` | Shell commands to run before the restart and after the cell has started again, for example to stop and start the applications that use the cell |
   | `restart_limit`, `restart_window` | After `restart_limit` restarts within `restart_window` seconds, the daemon gives up on the cell (see below) |

2. Start the daemon with the new configuration:

   **Board**

   ```bash
   systemctl restart jailhouse-cell-restartd
   journalctl -u jailhouse-cell-restartd
   ```

   The log starts with `restarting zephyr, zephyr-rpmsg when they fail`.

For each failed cell that the file names, the daemon runs the `before`
command, detaches the remote processor, if any, destroys the cell, creates
it, loads its images, starts it, and runs the `after` command. The log shows
`zephyr: restarting` and `zephyr: restarted`. Restarts back off: 0, 1, 3, 7,
15 and at most 30 s after the failure. After too many restarts, the daemon
gives up on the cell, and the log shows `zephyr: failed 5 times within
300 s, not restarted until it runs again`. With MediaTek Jailhouse `v26.1`,
the cell is still restarted again once its oldest restart is more than
`restart_window` seconds old. On the branch `scarthgap` after v26.1, the
cell stays failed until it has been seen running, for example after you
started it by hand (see `changes-since-v26.1.md` in
[Section 11](#11-related-documentation)).

The daemon restarts only the cells that fail. A cell that you create,
destroy or load by hand behaves as before; to keep a failed cell for
inspection, stop the daemon first (`systemctl stop jailhouse-cell-restartd`).

Further details:

- An image line without an address loads at 0. `restart_limit` and
  `restart_window` default to 5 and 300.
- If the `before` command fails, the restart is not attempted, and it counts
  as a restart.
- An unreadable or invalid configuration makes the daemon exit with an
  error, which its log shows; systemd then starts it again. Check a
  configuration by running the daemon by hand:
  `/usr/libexec/jailhouse/jailhouse-cell-restartd /etc/jailhouse/cell-restart.conf`.
- `Documentation/cell-restart.md` in MediaTek Jailhouse describes the
  daemon (see [Section 11](#11-related-documentation)).

### 8.5 Operating rules

- **Leave `tick_ms` at 100.** The tick period is the parameter `tick_ms` of
  the Jailhouse driver (`/sys/module/jailhouse/parameters/tick_ms`). With
  `tick_ms=0`, the cells' watchdogs are not checked; it is meant for tests.
  Set to 0 while Jailhouse is enabled, the kernel log says
  `jailhouse: tick stopped, the cells' watchdogs are not checked`; loading
  the driver with `tick_ms=0` is silent. When the ticks stop for long, the
  hypervisor console shows `WDT: no tick from the root cell for <n> ms, the
  cells' watchdogs are not checked`, and later `WDT: ticks from the root cell
  resumed`.
- **Detection needs the Linux kernel.** The cells' deadlines are checked only
  while the Linux kernel runs. If it hangs, the hardware watchdog resets the
  SoC within 31 s.
- **A new cell can take up to 5 s.** The daemon notices a cell that was
  created while it waited at its next check, at most 5 s later. The first
  failure of such a cell can therefore take up to 5 s to be restarted; later
  failures are restarted at once.
- **No pre-timeout.** A cell's watchdog resets the cell without an interrupt
  before; Zephyr's watchdog callbacks are not supported.
- **Both reboots restart the cell.** `sys_reboot(SYS_REBOOT_COLD)` (PSCI
  `SYSTEM_RESET`) and `sys_reboot(SYS_REBOOT_WARM)` (PSCI `SYSTEM_RESET2`)
  end the cell in the same way, and `hwinfo` then reports `RESET_SOFTWARE`
  in the restarted cell. A cell without a watchdog cannot reboot itself:
  both calls return `NOT_SUPPORTED`.

### 8.6 What was verified

On both EVKs, with the cells of this release:

- the 52 checks of the MediaTek Jailhouse regression, which cover the earlier
  chapters;
- an expiry fails only its cell, detected 0 to 100 ms late, also for a cell
  that spins with interrupts masked, on both CPUs of the SMP cell, and with
  Linux's own watchdog feeder stopped;
- a cell's chip reset, `SYSTEM_RESET` and `SYSTEM_RESET2` fail only that
  cell, and `STA` and `hwinfo` report the cause after each kind of end;
- Zephyr's watchdog tests (`wdt_basic_api`, `wdt_error_cases`) and the
  `task_wdt` sample pass in a cell, and `hwinfo` reports the reset cause
  after a timeout and after a reset;
- the daemon restarts each of the seven Zephyr cells, backs off and gives up
  as configured, runs ten expiry and restart cycles without leaking
  hypervisor memory, and restarts the RPMsg cell, after which RPMsg works
  again;
- on the Genio 700 EVK, a Linux kernel crash with cells running resets the
  SoC through the hardware watchdog within 31 s.

---

## 9. Troubleshooting

| Symptom | Likely cause | Remedy |
|---|---|---|
| `bitbake` fails with a `PermissionError` when it writes `/proc/self/uid_map` | The host restricts unprivileged user namespaces (for example, AppArmor on Ubuntu 24.04), which `bitbake` needs | Build on the verified Ubuntu 22.04 host, or allow user namespaces for `bitbake` as described in the Yocto Project documentation for your host |
| The host runs out of memory during the Yocto build | Too many parallel build tasks for the host's RAM | Reduce `BB_NUMBER_THREADS` and `PARALLEL_MAKE` (see [Section 3.3](#33-configuring-the-build)) |
| `genio-flash` waits, or reports that board control failed | The board is not in download mode | Use the Download and RST buttons (see [Section 4.3](#43-flashing-with-the-jailhouse-overlay)) |
| `bitbake` stops with `Nothing RPROVIDES 'jailhouse'` and a message like `jailhouse was skipped: jailhouse is not in DISTRO_FEATURES` | `jailhouse` is requested, for example by an `IMAGE_INSTALL` line, without the `jailhouse` distribution feature | Add `DISTRO_FEATURES:append = " jailhouse"` to `local.conf` and remove the `IMAGE_INSTALL` line: the feature installs Jailhouse by itself (see [Section 3.2](#32-enabling-the-jailhouse-feature)) |
| `bitbake` stops while it parses the recipes, with an error like `ERROR: .../jailhouse_git.bb: jailhouse is in DISTRO_FEATURES, but Jailhouse is not supported on ...` | The `jailhouse` feature is on for a machine other than `genio-510-evk` and `genio-700-evk`, for example `mt8370-evk`, `mt8390-evk` or a `-norboot` variant | Build for `genio-510-evk` or `genio-700-evk`, as the error says (see [Section 3.3](#33-configuring-the-build)), or turn the feature on for these two machines only (see [Section 3.2](#32-enabling-the-jailhouse-feature)) |
| `modprobe jailhouse` fails: module not found | The image was built without Jailhouse | Add `DISTRO_FEATURES:append = " jailhouse"`, rebuild and flash (see [Section 3.2](#32-enabling-the-jailhouse-feature)) |
| `jailhouse enable` fails, and the kernel log shows `jailhouse: request_mem_region failed for hypervisor memory.` | The Jailhouse overlay is not loaded, so Linux uses the hypervisor memory | Check `fw_printenv list_dtbo` and `/proc/iomem` (see [Section 4.4](#44-verifying-the-image-on-the-board)); flash again with `--load-dtbo` |
| `jailhouse enable` fails with `Invalid argument`, and `jailhouse console` shows `Cell "genio-<board>-evk" has vendor resources, but no unit handles them` | The hypervisor was built without `CONFIG_SOC=mt8188`, so it has no MediaTek units | Build Jailhouse with `CONFIG_SOC=mt8188`, as the IoT Yocto recipe does |
| `jailhouse enable` or `jailhouse cell create` fails with `Invalid argument`, and the kernel log shows `jailhouse: Configuration revision mismatch` | The cell file is from another release: MediaTek Jailhouse v26.1 uses revision 16, 1.0 used revision 15 | Use the cells of the same release as the hypervisor, as the image installs them (see [Section 10.2](#102-cells)) |
| `jailhouse cell create` fails with `Invalid argument` | Jailhouse is not enabled (for example, after a reboot) | Enable Jailhouse (see [Section 6.2](#62-enabling-jailhouse)) |
| `jailhouse cell create` fails with `File exists` | A cell of the same name exists, for example from an earlier run | Destroy the existing cell first (`jailhouse cell destroy <name>`; `jailhouse cell list` shows the names) |
| `jailhouse cell create` fails with `Device or resource busy` | Another cell uses the same CPUs or pins, for example a `uart-demo` cell, which also uses CPU 3 and UART1 | Destroy the other cell first |
| The cell state is `failed` | The cell accessed memory or a device that it does not own, or the image does not fit into its memory; or its watchdog expired, or it asked for a reset | Read `jailhouse console`: an `Unhandled data read`/`write` message names the address, and a `WDT:` message names a watchdog expiry (see [Chapter 8](#8-a-watchdog-for-the-cells)). Check that the image was built for the right board target, uses only the granted devices, and fits into 8 MiB (`system/memory_window`); use an AFE cell for audio images |
| No output on UART1, cell `running` | Wrong serial device or baud rate; another program reads the port; the image was loaded without `-a 0x8000`; the image was built for another board; an SMP image runs in a cell on other CPUs, such as `-zephyr-a78` | Check the device and 115200 baud; run `fuser /dev/ttyUSB<n>` on the host; reload with `-a 0x8000`; rebuild for the right board target; run SMP images only in the `-smp` cells (see [Section 6.5](#65-running-zephyr-on-two-cores-smp)) |
| UART1 shows `Failed to boot secondary CPU core 1 (MPID:0x200)` and a kernel panic; the cell stays `running` | An SMP image runs in a one-core cell, such as `-zephyr`: the hypervisor refuses to start CPU 2, which the cell does not own | Use the `-zephyr-smp` or `-zephyr-afe-smp` cell, or build the image for the single-core target (see [Section 6.5](#65-running-zephyr-on-two-cores-smp)) |
| A Zephyr image built from an older release of MediaTek Zephyr receives nothing on UART1 | `/dev/ttyS1` was opened on Linux, which left UART1 with DMA set until the next boot | Reboot the board, and do not open `ttyS1`; or use an image built from MediaTek Zephyr `v26.1`, which resets UART1 (see [Section 6.1](#61-opening-the-zephyr-console-uart1)) |
| The hypervisor console shows `WDT: no tick from the root cell for <n> ms` | The Jailhouse driver's tick stopped, for example with `tick_ms=0`; the cells' watchdogs are not checked meanwhile | Set `tick_ms` back to 100 (see [Section 8.5](#85-operating-rules)); `WDT: ticks from the root cell resumed` follows |
| `uart-demo` prints unreadable characters or nothing | A Zephyr cell ran before and left UART1's high-speed register set, and its reset was skipped or did not take: the reset works only while UART1's clock is on, after a Zephyr run and before Linux uses `ttyS1`; or the terminal is not at 38400 baud | Run a Zephyr cell once, then `devmem2 0x11001224 w 0` with no cell running on UART1; set the terminal to 38400 baud; if `ttyS1` was opened, reboot first (see [Section 6.10](#610-optional-checking-a-cell-with-the-uart-demo-inmate)) |
| After a new `-zephyr-rpmsg` cell, Zephyr stays at `Awaiting VIRTIO config ready`, and Linux logs `msg received with no recipient` | The previous cell was destroyed while Linux was attached, so the remote processor is still `attached` | Write `detach` to `/sys/class/remoteproc/remoteproc<n>/state` until it reads `detached`, then run `rpmsg-test` again (see [Section 7.4](#74-rpmsg-with-linux)) |
| `jailhouse cell stats` fails with `setupterm: could not find terminal` | The command was started without a terminal, or with a terminal type unknown to the board | Use `adb shell -t` or an interactive `adb shell`, and set `TERM=xterm` if needed |
| Audio samples run but capture silence or report a DMA position outside the buffer | The audio power domain is off, the cell is not an AFE cell, the image was built without `mtk-afe`, or wires are missing | Work through [Section 7.3](#73-audio-samples) |
| Zephyr code runs slower than expected, or its processing times vary from run to run | Linux's `schedutil` governor lowers the clock of Zephyr's cluster while Linux is idle | Select the `performance` governor (see [Section 6.4](#64-choosing-a-cell)) |
| A Linux CPU is missing from `/sys/devices/system/cpu/online` | A cell uses it | Expected; `jailhouse cell destroy` returns it to Linux |
| When a cell is created, the kernel logs lines like `IRQ308: set affinity failed(-22).` | Linux takes the cell's CPUs offline and sets the affinity of its interrupts again. Some interrupts accept no change of affinity; Linux logs one line for each of them and each CPU. They are not delivered to the cell's CPUs and keep working. The interrupt numbers differ between the boards and between boots | None: the messages are harmless, on both boards |
| Zephyr build fails because CMake or Python is too old | The host provides versions below CMake 3.28 or Python 3.12 | Use Ubuntu 24.04, or install newer versions (see [Section 5.1](#51-installing-the-host-dependencies)) |

---

## 10. Reference

### 10.1 Memory map

The Jailhouse overlay removes four areas from the memory that Linux may use:

| Physical address | Size | Use |
|---|---|---|
| `0x6ac00000` - `0x6affffff` | 4 MiB | Jailhouse hypervisor |
| `0x6b000000` - `0x6b7fffff` | 8 MiB | Inmate memory of the Zephyr cells; Zephyr sees it at `0x8000` |
| `0x6b800000` - `0x6b9fffff` | 2 MiB | Virtual PCI host: configuration space and the BARs of the ivshmem device |
| `0x6ba00000` - `0x6bafffff` | 1 MiB | Shared memory of the ivshmem device, between the root cell and a `-zephyr-rpmsg` cell (reserved, `no-map`) |

The AFE cells also share the audio DMA memory at `0x61000000` (8 MiB) with
Linux.

### 10.2 Cells

The `jailhouse` package installs these cell configurations in
`/usr/share/jailhouse/cells/` (`<board>` is `510` or `700`):

| File | Cell name | Description |
|---|---|---|
| `genio-<board>-evk.cell` | `genio-<board>-evk` | Root cell (system configuration): Linux, all CPUs, and a virtual PCI host with one ivshmem device. Used by `jailhouse enable`. |
| `genio-<board>-evk-zephyr.cell` | `zephyr` | Zephyr on CPU 3 |
| `genio-<board>-evk-zephyr-a78.cell` | `zephyr-a78` | Zephyr on a Cortex-A78 (CPU 5 / CPU 7) |
| `genio-<board>-evk-zephyr-smp.cell` | `zephyr-smp` | Zephyr on CPU 2 and 3 |
| `genio-<board>-evk-zephyr-a78-smp.cell` | `zephyr-a78-smp` | Zephyr on both Cortex-A78 cores (CPU 4 and 5 / CPU 6 and 7) |
| `genio-<board>-evk-zephyr-afe.cell` | `zephyr-afe` | As `-zephyr`, plus the audio front end |
| `genio-<board>-evk-zephyr-afe-a78.cell` | `zephyr-afe-a78` | As `-zephyr-a78`, plus the audio front end |
| `genio-<board>-evk-zephyr-afe-smp.cell` | `zephyr-afe-smp` | As `-zephyr-smp`, plus the audio front end |
| `genio-<board>-evk-zephyr-afe-a78-smp.cell` | `zephyr-afe-a78-smp` | As `-zephyr-a78-smp`, plus the audio front end |
| `genio-<board>-evk-zephyr-rpmsg.cell` | `zephyr-rpmsg` | As `-zephyr`, plus the ivshmem device shared with Linux, for RPMsg |
| `genio-<board>-evk-uart-demo.cell` | `uart-demo` | The `uart-demo` inmate on CPU 3 |

Each cell is named after its file without the board prefix. The image
contains only the cells of the board it was built for. The hypervisor, the
driver, the tool and the cells of a release belong together: the cell
configuration format of MediaTek Jailhouse v26.1 is revision 16, and cells
of 1.0 (revision 15), of upstream Jailhouse or of other trees do not load.

In 1.0, every Zephyr cell was named `zephyr`. A script that names a cell
should read the name from the cell file: 32 bytes at offset 8, padded with
NUL bytes, for example
`dd if=<file> bs=1 skip=8 count=32 2>/dev/null | tr -d '\0'`. The samples'
`tools/genio-inmate.sh` does this.

### 10.3 Resources of the Zephyr cells

All Zephyr cells grant:

| Resource | Details |
|---|---|
| CPUs | See [Section 10.2](#102-cells) |
| Memory | 8 MiB at physical address `0x6b000000`, mapped at `0x8000`; the image is loaded and started at `0x8000` |
| UART1 | Registers at `0x11001200`, interrupt SPI 142, clock gate 23 of `infracfg_ao`, and its pins GPIO 33 and 34 |
| GPIO | GPIO 38 and GPIO 40 (header pins 22 and 18), with their external interrupts EINT 38 and EINT 40 |
| Watchdog | A watchdog of the cell's own at `0x10007000`, with the registers of the TOPRGU (see [Chapter 8](#8-a-watchdog-for-the-cells)) |

The AFE cells additionally grant:

| Resource | Details |
|---|---|
| Audio front end | Registers at `0x10b10000` (64 KiB), shared with Linux |
| Clock, PLL and infrastructure registers | The first 4 KiB of `topckgen` (`0x10000000`) and of `apmixedsys` (`0x1000c000`), `infracfg_ao` from `0x10001400` to `0x10001fff` (32-bit accesses), and the page at `0x10b91000`, shared with Linux |
| Audio reset | The audio subsystem reset (`AUDIO_SW_RST`) through the watchdog's reset register; writes to the other resets are ignored |
| Audio DMA memory | 8 MiB at `0x61000000`, shared with Linux |
| Secure monitor call | `MT8188_SIP_AUDIO_CONTROL` |
| eTDM pins | GPIO 4-6, 11, 107-110, 114-117 and 125-128 |

The `-zephyr-rpmsg` cells additionally grant:

| Resource | Details |
|---|---|
| ivshmem device | Virtual PCI device `00:00.0`, the second of its two peers; in Linux, the first peer, it is `0001:00:00.0` |
| Shared memory | At `0x6ba00000`: a 4 KiB state table (read-only), 768 KiB that both peers can write, and 16 KiB of output for each peer, writable by that peer only |
| Interrupt | The device's interrupt, SPI 74 (GIC interrupt ID 106) of the cell; in Linux, SPI 72 (ID 104) |

Jailhouse mediates the GPIO, external interrupt and clock gate registers that
Linux and the cells share: each cell can read and change only the fields of
the pins and clock gates it owns. External interrupts of a cell's pins are
delivered to the cell. The pin configuration registers (pull, drive strength,
input enable) are not mediated and stay with Linux.

To adapt a cell, for example to give Zephyr other pins, edit its block in
the table of your board in MediaTek Jailhouse,
`configs/arm64/genio-<board>-evk-cells.c`, and rebuild Jailhouse; in IoT
Yocto, add the change as a patch to the `jailhouse` recipe, for example in a
`.bbappend`. The cell keeps its file name and its name. The comments at the
top of the table and of `configs/arm64/genio-evk.h` describe the lists. A
cell gets its watchdog with a `WDT()` entry, and the audio reset with
`WDT(MT8188_TOPRGU_AUDIO_SW_RST)`. Entries for EINTs, GPIO pins and clock
gates must start at a multiple of 32; otherwise the hypervisor refuses the
cell and names the entry. The build checks the CPUs, pins and interrupts;
`jailhouse config check` checks the cells against each other and against the
root cell (see the repository's `CONTRIBUTING.md`). The CPUs of the `-smp` cells must be the cores that the
Zephyr SMP board variants enable, in `boards/mediatek/common/genio-evk-smp.dtsi`
of MediaTek Zephyr, and those of the `-a78-smp` cells the cores that the
overlay of [Section 6.5](#65-running-zephyr-on-two-cores-smp) enables.

### 10.4 CPU and MPIDR map

Multi-core Zephyr images address CPUs by their MPIDR value.

| Linux CPU | Genio 510 EVK | Genio 700 EVK |
|---|---|---|
| 0 | Cortex-A55, MPIDR `0x000` | Cortex-A55, MPIDR `0x000` |
| 1 | Cortex-A55, `0x100` | Cortex-A55, `0x100` |
| 2 | Cortex-A55, `0x200` | Cortex-A55, `0x200` |
| 3 | Cortex-A55, `0x300` | Cortex-A55, `0x300` |
| 4 | Cortex-A78, `0x600` | Cortex-A55, `0x400` |
| 5 | Cortex-A78, `0x700` | Cortex-A55, `0x500` |
| 6 | — | Cortex-A78, `0x600` |
| 7 | — | Cortex-A78, `0x700` |

Under Jailhouse, PSCI calls from a cell must use the `smc` conduit. A cell can
start only its own CPUs; `CPU_ON` for any other CPU returns `DENIED`.

### 10.5 On-board files

| Path | Content |
|---|---|
| `/usr/sbin/jailhouse` | Jailhouse command-line tool |
| `/lib/firmware/jailhouse.bin` | Hypervisor firmware, loaded by `jailhouse enable` |
| `/lib/modules/<kernel>/updates/driver/jailhouse.ko` | Jailhouse driver |
| `/usr/share/jailhouse/cells/` | Cell configurations |
| `/usr/share/jailhouse/inmates/` | Demo inmates (`uart-demo.bin`, `gic-demo.bin`, `ivshmem-demo.bin`) |
| `/usr/libexec/jailhouse/` | Helper tools of the `jailhouse` command, for example `jailhouse-cell-stats`, and the cell restart daemon `jailhouse-cell-restartd` |
| `/etc/jailhouse/cell-restart.conf` | The cells that the restart daemon restarts; you create it (see [Section 8.4](#84-restarting-failed-cells)) |
| `/sys/devices/jailhouse/` | Hypervisor and cell state, and statistics |
| `/sys/module/jailhouse/parameters/tick_ms` | The period of the watchdog tick, in ms (see [Section 8.5](#85-operating-rules)) |

### 10.6 Command summary

| Command (on the board) | Purpose |
|---|---|
| `modprobe jailhouse` | Load the Jailhouse driver |
| `jailhouse enable /usr/share/jailhouse/cells/$(uname -n).cell` | Start the hypervisor; Linux becomes the root cell |
| `jailhouse cell create <cell file>` | Create a cell and move its resources from Linux to the cell |
| `jailhouse cell load <name> <image> -a 0x8000` | Load a Zephyr image |
| `jailhouse cell start <name>` | Start the cell |
| `jailhouse cell list` | List the cells and their state |
| `jailhouse cell stats <name>` | Show VM exit statistics (needs a terminal) |
| `jailhouse console [-f]` | Show (and follow) the hypervisor console |
| `jailhouse cell shutdown <name>` | Stop the cell, keep its resources |
| `jailhouse cell destroy <name>` | Remove the cell and return its resources to Linux |
| `jailhouse disable` | Destroy all cells and stop the hypervisor |

### 10.7 Known limitations

- Jailhouse and its cells do not persist across a reboot. Enable Jailhouse
  and start the cell again after each boot.
- Only one Zephyr cell can exist at a time. All Zephyr cells use the same
  memory window, UART1 and GPIO pins.
- Zephyr can use only the devices that its cell grants. Other devices stay
  with Linux.
- Isolation covers memory and granted devices, not yet Linux's
  availability. At `v26.1`, a Zephyr cell without the audio front end is
  confined to its memory and to the devices and register fields that it is
  granted (for the AFE cells, see the caution in
  [Section 6.4](#64-choosing-a-cell)), but a fault in any cell can still stop
  or disturb Linux. Fixes land on the branch `scarthgap` of MediaTek
  Jailhouse after v26.1; its
  [`changes-since-v26.1.md`](https://github.com/mtk-jailhouse/jailhouse/blob/scarthgap/Documentation/changes-since-v26.1.md)
  lists them.
- The AFE cells share the audio front end, its clocks and the audio power
  domain with Linux. Linux must keep the audio power domain on and must not
  use the eTDM ports while an AFE cell runs.
- The AFE cells are not isolated from Linux: they share audio and clock
  hardware with Linux that Jailhouse does not yet mediate, so they can
  reach memory outside the cell and stop or disturb the whole system. Run
  in them only software that you trust as much as Linux (see the caution in
  [Section 6.4](#64-choosing-a-cell)).
- After an AFE cell has run, restart the board before you use Linux's audio
  through the audio front end again. Until the restart, do not play or
  record there from Linux, also not with Jailhouse disabled or after setting
  the audio power control back to `auto`: the board can stop and is then
  restarted by its watchdog.
- Linux sets the clocks of both CPU clusters. Zephyr runs at the frequency
  that Linux selects for the cluster of its CPUs (see
  [Section 6.4](#64-choosing-a-cell)).
- Multi-core cells start their CPUs only through PSCI over `smc`.
- More cores in a cell do not speed up interrupt handling: one core runs a
  handler. They help only work that runs in parallel.
- Linux can change the pin configuration (pull, drive strength, input
  enable) of the cells' pins; Jailhouse does not mediate these registers.
- Linux cannot use the hardware debounce or the event registers of its
  external interrupts: Jailhouse ignores Linux's writes to them.
- Keeping Linux's power management away from a cell's devices, such as the
  audio front end, relies on Linux: the power domains' bus protection stays
  with Linux.
- The AFE cells do not get the audio front end's interrupt; the Zephyr audio
  driver polls.
- Linux does not notice when a `-zephyr-rpmsg` cell is destroyed: detach
  Linux first (see [Section 7.4](#74-rpmsg-with-linux)). The cell restart
  daemon does this itself.
- The cells' watchdogs are checked on the Jailhouse driver's tick, so their
  expiry is detected only while the Linux kernel runs, and at most one tick
  (100 ms) late. If the Linux kernel hangs, the hardware watchdog resets the
  SoC within 31 s (see [Section 8.5](#85-operating-rules)).
- A cell's watchdog raises no interrupt before it expires. A cell without a
  watchdog cannot reboot itself: PSCI `SYSTEM_RESET` and `SYSTEM_RESET2`
  return `NOT_SUPPORTED` (see [Section 8.1](#81-how-the-watchdogs-work)).
- Opening Linux's `/dev/ttyS1` disturbs UART1 until the next boot (see
  [Section 6.1](#61-opening-the-zephyr-console-uart1)), and after a Zephyr
  cell has run, `uart-demo` needs UART1's high-speed register reset (see
  [Section 6.10](#610-optional-checking-a-cell-with-the-uart-demo-inmate)).
- The MediaTek Jailhouse release notes list all limitations of the release
  (see [Section 11](#11-related-documentation)).

---

## 11. Related documentation

| Document | Address |
|---|---|
| IoT Yocto: Get Started | <https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started.html> |
| IoT Yocto: Linux build environment | <https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/env-setup/build-env-linux.html> |
| IoT Yocto: Linux tool environment | <https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/env-setup/flash-env-linux.html> |
| IoT Yocto: Build from Source Code | <https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/build-code.html> |
| IoT Yocto: Board connection | <https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/connect.html> |
| IoT Yocto: Flash Image to Board | <https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/flash.html> |
| Zephyr Getting Started Guide | <https://docs.zephyrproject.org/latest/develop/getting_started/index.html> |
| MediaTek Zephyr Samples, with the hardware setup in `doc/hardware.md` and the audio prerequisites in `audio/README.md` | <https://github.com/mtk-zephyr/samples> |
| MediaTek Zephyr | <https://github.com/mtk-zephyr/mtk-zephyr> |
| MediaTek Jailhouse | <https://github.com/mtk-jailhouse/jailhouse> |
| MediaTek Jailhouse `v26.1` release notes | <https://github.com/mtk-jailhouse/jailhouse/blob/scarthgap/Documentation/v26.1-release-notes.md> |
| Changes on `scarthgap` after v26.1 (`changes-since-v26.1.md`) | <https://github.com/mtk-jailhouse/jailhouse/blob/scarthgap/Documentation/changes-since-v26.1.md> |
| Restarting failed cells (`cell-restart.md`) | <https://github.com/mtk-jailhouse/jailhouse/blob/scarthgap/Documentation/cell-restart.md> |
| The cell configuration format (`configuration-format.md`) | <https://github.com/mtk-jailhouse/jailhouse/blob/scarthgap/Documentation/configuration-format.md> |
| Jailhouse project | <https://github.com/siemens/jailhouse> |

[iot-get-started]: https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started.html
[iot-build-env]: https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/env-setup/build-env-linux.html
[iot-flash-env]: https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/env-setup/flash-env-linux.html
[iot-build-code]: https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/build-code.html
[iot-connect]: https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/connect.html
[iot-flash]: https://genio.mediatek.com/doc/iot-yocto/latest/sw/yocto/get-started/flash.html
[zephyr-gsg]: https://docs.zephyrproject.org/latest/develop/getting_started/index.html
[zephyr-gsg-deps]: https://docs.zephyrproject.org/latest/develop/getting_started/index.html#install-dependencies

---

## Revision history

| Revision | Date | Changes |
|---|---|---|
| 0.9 | 2026-10-04 | Initial draft for review |
| 0.9.1 | 2026-10-08 | UART0 named by its board label only. Linux sets the clocks of both CPU clusters; use the `performance` governor for measurements (Sections 6.4, 6.6, 9.7). How an SMP image fails in a cell other than an SMP cell (Section 6.5). Two new troubleshooting entries. The hypervisor of mtk-v1.0: its start-up messages (Section 6.2), and pin configuration registers that stay with Linux (Sections 9.3, 9.7). Section numbers as in revision 0.9.1. |
| 1.0 | 2026-10-08 | First release, for MediaTek Jailhouse `mtk-v1.0.0` and Genio Zephyr `mtk-genio-v1.0.0`. RPMsg with Linux (Section 7.4). The layer's `jailhouse` recipe builds the release branch `mtk-v1.0` and installs the cells of one board (Sections 2.2, 3.3, 4.4, 9.2). The Zephyr workspace is created at the release tag (Section 5.2). Known limitations in step with the release notes (Section 9.7). Two new troubleshooting entries. Section numbers as in revision 1.0. |
| 26.1 | 2026-11-03 | Release for MediaTek Jailhouse `v26.1` (developed as 1.1, which has no release of its own) with IoT Yocto v26.1, and MediaTek Zephyr and MediaTek Zephyr Samples at their tags `v26.1`, on Zephyr 4.5.0 (Sections 2.2, 2.3, 5.2). Jailhouse is built with the `jailhouse` feature of IoT Yocto v26.1, which stops the build on other machines, and its overlay `jailhouse.dtbo` (Chapters 3, 4 and 9). The version that the driver and the hypervisor report (Section 4.4). A watchdog for each Zephyr cell, and the cell restart daemon (Chapter 8; the former Chapters 8-10 are now 9-11). Each cell is named after its file (Sections 6.3-6.5, 7.4, 10.2, 10.6). Configuration format revision 16; the AFE cells no longer map the reset block (Sections 10.2, 10.3). The UART1 rules (Sections 6.1, 6.10). Limitations in step with the release notes (Section 10.7). The cells on both Cortex-A78 cores, `-zephyr-a78-smp` and `-zephyr-afe-a78-smp`, and their clock (Sections 6.4, 6.5, 10.2), cacheable audio buffers (Section 7.3), and what more cores in a cell do and do not speed up (Section 10.7). Single-core images receive their device interrupts in a two-core cell too: Zephyr routes each one to the CPU that enables it (Section 5.4). |
| after 26.1 | 2026-12-15 | Corrections: no IoT Yocto release is named, because, as of December 2026, the `jailhouse` feature is not yet part of a published IoT Yocto release; until it is, IoT Yocto v26.0 with revision 1.0 of this guide (header, Sections 2.2, 3.1, 3.2). A caution on the AFE cells, which are not isolated from Linux as the other cells are, and the clock, PLL and infrastructure registers that they map (Sections 6.4, 10.3, 10.7). What the isolation of the cells covers at v26.1 (Section 10.7). Restart the board before using Linux's audio after an AFE cell (Sections 7.3, 10.7). The messages that the kernel logs when a cell is created, on both boards (Chapter 9). With MediaTek Jailhouse `v26.1`, destroy and create a cell instead of reloading an image that uses pin interrupts, and do not leave such a cell failed after a fault (Section 6.8). Keep the restart daemon's configuration file owned by root and writable only by root; with MediaTek Jailhouse `v26.1`, a cell that the daemon gave up on is restarted again once its oldest restart is more than `restart_window` seconds old (Section 8.4). Where the fixes after v26.1 are listed (Sections 10.7, 11). With MediaTek Zephyr `v26.1`, audio buffers whose address and size are multiples of 64 bytes (Section 7.3). |
