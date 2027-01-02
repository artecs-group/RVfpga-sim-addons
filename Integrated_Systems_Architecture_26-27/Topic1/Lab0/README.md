# Lab 0 - Environment Setup

**Integrated Systems Architecture (2026–27)**

The aim of this lab is to prepare your computer for the laboratory sessions of the course. You should complete this lab **before the first laboratory session**.

Throughout the course, we will use **Ripes** to study the RISC-V architecture and **RVfpga** to work with a RISC-V processor and its system-on-chip (SoC). The different tools will be introduced progressively in subsequent labs. The first laboratory session (Lab 1) will focus on Ripes.

We will work with Ubuntu 24.04 LTS. You can choose either of the following options:

- **[Option A: Preconfigured virtual machine](#option-a-preconfigured-virtual-machine).** Use the Ubuntu virtual machine provided for the course, which includes all the software and materials needed for the labs.
- **[Option B: Native Ubuntu 24.04 LTS](#option-b-native-ubuntu-2404-lts).** Use a native Ubuntu installation and install the software and download the materials yourself.

Both options provide the same working environment for the labs. Choose whichever best suits your computer and your preferences.

<!-- Instructor draft, 2027-01-02: complete the VM and archive download links, final VM distribution format and login, native Ubuntu test, Ripes version and launcher, platformio.ini portability, and hardware validation before publication. The document describes the intended final distribution, not the current experimental VM. -->

## Option A: Preconfigured Virtual Machine

The virtual machine (VM) provided for the course is based on **Ubuntu 24.04 LTS (64-bit)** and is prepared for VMware Workstation on x86-64 computers.

### 1. Download the virtual machine

- **RVfpga_Ubuntu24:** download link to be provided.

The VM is a large file. Use a reliable Internet connection, ensure that the download completes successfully, and check that you have enough free disk space. Keep the downloaded file until you have confirmed that the VM works correctly.

### 2. Install VMware and open the virtual machine

1. Download and install **VMware Workstation Pro** on your Windows or Linux computer from the [Broadcom Support Portal](https://support.broadcom.com/).
2. Open the downloaded virtual machine in VMware Workstation. If it is provided as an OVA or OVF appliance, import it. If it is provided as a compressed VMware VM folder, extract it first, then open its `.vmx` file.
3. Check the VM configuration before starting it. Our reference configuration is:

   | Component | Configuration |
   | --- | --- |
   | Guest operating system | Ubuntu 24.04 LTS (64-bit) |
   | Memory | 8 GB |
   | Virtual CPUs | 4 |
   | Virtual disk | Approximately 200 GB, dynamically allocated |
   | Network | NAT |
   | 3D acceleration | Disabled |

   The virtual disk capacity is not the amount of host disk space initially occupied by the VM. Leave sufficient free space for the extracted VM, snapshots and future work. If your computer has limited memory or CPU resources, reduce the VM allocation as needed while leaving enough resources for the host operating system.

4. Start the VM and log into Ubuntu using the credentials provided with the VM.

> [!NOTE]
> The reference VM targets x86-64 (Intel/AMD) computers. If you have an ARM-based computer, including an Apple Silicon Mac, contact the instructor before downloading the VM. Do not assume that this x86-64 VM can be used on an ARM host. Other hypervisors and host platforms have not yet been validated for this version.

<!-- TODO: add the final VMware installation/import steps and, if useful, a short video; confirm the distribution file format, download size, minimum practical host resources, and guest login credentials. -->

### 3. Check the environment

The distributed VM already contains the required software, simulators, source code and example projects. There is **no need to download the sources separately or reinstall the tools**.

Skip Option B and go directly to [Course materials](#course-materials) and [Final checks](#final-checks).

## Option B: Native Ubuntu 24.04 LTS

You can work directly on Ubuntu without using a virtual machine. If you already have Ubuntu 24.04 LTS Desktop (x86-64), skip the operating system installation and go to step 2.

### 1. Install Ubuntu (if necessary)

You can install Ubuntu as your only operating system or alongside your existing Windows installation in a **dual-boot** configuration. With dual boot, you choose which operating system to start when you turn on your computer.

> [!WARNING]
> Before modifying any disk partitions, make a complete backup of your important files and verify that you can recover your existing operating system. If Windows uses BitLocker or device encryption, save the recovery key and resolve any encryption-related installer warnings before modifying the disk. If you are unsure about the disk setup, ask the instructor for assistance before proceeding.

1. Download the [Ubuntu 24.04 LTS Desktop image (64-bit)](https://releases.ubuntu.com/24.04/).
2. Create a bootable USB drive using a tool such as [Rufus](https://rufus.ie/) (Windows) or [balenaEtcher](https://etcher.balena.io/). The contents of the selected USB drive will be erased.
3. Boot your computer from the USB drive and start the Ubuntu installer.
4. Choose the appropriate installation option:
   - **Ubuntu only:** install Ubuntu on the intended disk. Select the erase-disk option only if you intend to delete its existing operating systems and files.
   - **Dual boot with Windows:** choose the option to install Ubuntu alongside Windows, if available, verify the selected disk and partitions, and allocate sufficient space to Ubuntu. Do not use the erase-disk option if you want to keep Windows. If the alongside option is unavailable, stop and ask for help rather than guessing how to partition the disk manually.
5. Complete the installation, restart the computer, and check that Ubuntu starts correctly. If you have configured dual boot, also check that Windows still starts.

The instructor will provide videos illustrating both a native Ubuntu installation and a dual-boot installation with Windows.

<!-- TODO: add selected Ubuntu 24.04 installation and Windows dual-boot video links. -->

### 2. Install the software and download the course materials

Follow the instructions in [Installing the RVfpga and Ripes Tools in a Clean Ubuntu Environment](InstallRVfpgaUbuntu.md).

Unlike the preconfigured VM, a native Ubuntu installation does not yet include the course software or materials. The installation guide explains how to set up the tools and obtain the complete `RVfpgaRipes_Sources` package.

Once you have completed these instructions, continue with the following section.

## Course materials

Regardless of the option you have chosen, the course materials must be located in the following directory in your Ubuntu home folder:

```text
~/RVfpgaRipes_Sources/
├── Ripes/
└── RVfpga/
    ├── Projects/
    └── ...
```

- **`Ripes/`:** the Ripes simulator and the associated course materials.
- **`RVfpga/`:** the RVfpga sources, simulators (including their source code and ready-to-use executables), and other resources needed for the labs.
- **`RVfpga/Projects/`:** all the RVfpga example projects and laboratory projects distributed with the environment.

The rest of the RVfpga directory structure must be preserved. In particular, do not extract the two directories separately or move individual projects to unrelated locations.

The symbol `~` refers to your own Ubuntu home directory. For example, it refers to `/home/rvfpga` in the reference VM but may refer to a different directory in a native installation. Throughout the labs, paths will be expressed relative to this home directory or the project directory whenever possible.

## Final checks

Before the first laboratory session:

1. Ensure that Ubuntu starts correctly and that you can open a terminal and a web browser.
2. Open your Ubuntu home folder and check that `RVfpgaRipes_Sources` contains both `Ripes` and `RVfpga`, with `Projects` inside `RVfpga`.
3. Launch **Ripes** from its supplied executable in the `Ripes` directory and verify that its graphical interface opens.
4. Open **Visual Studio Code** and check that the PlatformIO IDE extension is installed.

You do not need to carry out any RVfpga simulation or use the physical FPGA board at this stage. We will learn to use these tools in the corresponding laboratory sessions.

Your computer is now prepared for **Lab 1**, where we will work with Ripes.
