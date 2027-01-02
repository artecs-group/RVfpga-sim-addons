# Installing the RVfpga and Ripes Tools in a Clean Ubuntu Environment

This guide explains how to install the tools and materials used in the course on a clean **Ubuntu 24.04 LTS Desktop (64-bit, x86-64)** system.

Follow these instructions if you have chosen a native Ubuntu installation in [Lab 0](README.md). They also apply if you have created your own Ubuntu 24.04 virtual machine instead of using the preconfigured one. If you are using the distributed VM, these steps have already been carried out for you.

<!-- Instructor draft, 2027-01-02: the VS Code, PlatformIO, GTKWave, Verilator, libwebsockets and GTK 3 installation steps have been tested in the Ubuntu 24.04 reference VM. ViDBo and Pipeline rebuilds and initial launches have passed in VMware. The archive, Ripes executable, native installation, remaining simulators, portable project paths and Nexys A7 hardware configuration must still be validated. Finalize these sections before distributing to students. -->

Run the following commands in an Ubuntu terminal (`Ctrl+Alt+T`) as your regular user. Use `sudo` only where indicated.

## 1. Prepare Ubuntu

Verify the installed version and architecture:

```bash
lsb_release -a
uname -m
```

The Ubuntu release should be `24.04` and the architecture should be `x86_64`.

Update the system and install the basic development tools:

```bash
sudo apt update
sudo apt upgrade
sudo apt install -y build-essential python3-venv git curl unzip usbutils
```

Restart Ubuntu if requested. Do not upgrade to a different Ubuntu release while following this guide.

## 2. Install Visual Studio Code and PlatformIO

PlatformIO is an integrated development environment for embedded systems, provided as an extension for Visual Studio Code. We will use it to compile, run and debug RISC-V programs with RVfpga.

### 2.1. Install Visual Studio Code

1. Open a web browser and visit the [Visual Studio Code download page](https://code.visualstudio.com/Download).
2. Download the Linux **`.deb` x64** package.
3. Open an Ubuntu terminal and run:

   ```bash
   cd ~/Downloads
   ls code*.deb
   sudo apt install ./code*.deb
   ```

   These commands assume that there is exactly one matching installer in `Downloads`. If several versions are present, replace `code*.deb` with the name of the package you have just downloaded.

4. Launch Visual Studio Code:

   ```bash
   code
   ```

### 2.2. Install PlatformIO IDE

1. In Visual Studio Code, open the **Extensions** view (`Ctrl+Shift+X`).
2. Search for **PlatformIO IDE** (extension ID: `platformio.platformio-ide`).
3. Click **Install** and wait for the extension to finish installing PlatformIO Core and its dependencies. Reload Visual Studio Code if requested.
4. Check that the PlatformIO icon appears in the left-hand Activity Bar.

PlatformIO manages its own Python environment. Ubuntu 24.04 uses Python 3.12; `python3-venv` is already installed in Step 1. The old `python3-distutils` package is not required. Do not install an additional system-wide copy of PlatformIO.

To verify that PlatformIO Core is available, open a terminal and run:

```bash
~/.platformio/penv/bin/pio --version
```

If `pio` is not recognized in a normal terminal, use the full path above. This does not necessarily mean that PlatformIO is missing.

## 3. Install GTKWave and the RVfpga simulator dependencies

We will use GTKWave to inspect the traces produced by RVfpga-Trace. ViDBo uses the libwebsockets library, and Pipeline uses GTK 3. Verilator is required to rebuild the RVfpga simulators from their sources.

Install these tools and development libraries from the Ubuntu repositories:

```bash
sudo apt install -y gtkwave verilator libwebsockets-dev libgtk-3-dev
```

Verify the installation:

```bash
gtkwave --version
verilator --version
```

> [!IMPORTANT]
> The RVfpga simulators supplied for this course must be compatible with Ubuntu 24.04. Do not use the old Ubuntu 22.04 ViDBo executable: it depends on an older version of libwebsockets. The updated package will contain the compatible executables and their source code, so recompiling the simulators should not be necessary for normal use.

## 4. Download the RVfpga and Ripes materials

**This download is only needed if you are preparing your own Ubuntu environment.** The same materials are already included in the preconfigured virtual machine.

Download the complete course package:

- **`RVfpgaRipes_Sources.zip`:** download link to be provided.

Extract the package in your Ubuntu home directory. For example, if you have downloaded the ZIP file into `Downloads`, run:

```bash
cd ~
unzip ~/Downloads/RVfpgaRipes_Sources.zip
```

Alternatively, use Ubuntu's file manager to extract the archive in your home directory. Check that you do not create an additional nested `RVfpgaRipes_Sources` directory. If you already have a copy of the materials, back it up before replacing files.

The resulting directory structure should be:

```text
~/RVfpgaRipes_Sources/
├── Ripes/
└── RVfpga/
    ├── Projects/
    └── ...
```

The complete RVfpga source tree, simulator sources and executables, and all supplied RVfpga projects are included in this archive. There is no need to obtain the individual project archives used in older versions of the labs.

<!-- TODO: confirm ZIP filename, internal directory layout, package link, size, executable permissions and redistribution permissions for all bundled third-party material. -->

## 5. Prepare Ripes

The course package includes the Ripes Linux AppImage. Install the FUSE 2 compatibility library required by AppImages on Ubuntu 24.04:

```bash
sudo apt install -y libfuse2t64
```

Use the supplied Ripes executable, rather than downloading a different version. The intended filename in our package is `Ripes.AppImage`:

```bash
cd ~/RVfpgaRipes_Sources/Ripes
chmod +x Ripes.AppImage
./Ripes.AppImage
```

The Ripes graphical interface should open. Close it once you have checked that the application starts successfully.

<!-- TODO: confirm the selected Ripes release, final filename and required dependencies on the reference VM as well as native Ubuntu, and update this section if the supplied executable differs. -->

## 6. Prepare the RVfpga projects and toolchain

The RISC-V compiler, debug tools and supporting packages are managed by PlatformIO. To initialize the environment, open Visual Studio Code and select **File > Open Folder**. Open a supplied RVfpga PlatformIO project from:

```text
~/RVfpgaRipes_Sources/RVfpga/Projects/
```

A PlatformIO project contains a `platformio.ini` configuration file. If prompted to trust the workspace, confirm only if you have obtained the materials from the course download link.

Wait for PlatformIO to initialize the project and download its required packages, including the CHIPS Alliance development platform, RISC-V toolchain and applicable debugging tools. Select **Build** in the PlatformIO project tasks and verify that the project compiles successfully. The first build may take longer because PlatformIO has to retrieve the packages.

This is just an installation check; you do not need to run or analyze the program. The use of RVfpga will be introduced in later labs.

The supplied projects must use paths consistent with the course directory structure. If a project contains an absolute path that points to `/home/rvfpga/`, update it to match your own Ubuntu home directory. In particular, check the simulator and bitstream paths in `platformio.ini` if applicable.

<!-- TODO: choose a specific simple project for the build check, pin the tested CHIPS Alliance/platform/toolchain versions in projects, and replace absolute paths with verified portable paths before publishing. Check that all required PlatformIO packages are present in the final VM, including Whisper when needed. -->

## 7. Prepare USB/JTAG access for the Nexys A7 board

We will use a physical Nexys A7 FPGA board in later laboratory sessions. On Linux, USB permissions must be configured so that PlatformIO and its debugger can access the board from a regular user account.

Install the PlatformIO USB device rules:

```bash
cd ~/Downloads
curl -fL https://raw.githubusercontent.com/platformio/platformio-core/develop/platformio/assets/system/99-platformio-udev.rules -o 99-platformio-udev.rules && sudo install -m 644 99-platformio-udev.rules /etc/udev/rules.d/99-platformio-udev.rules
sudo udevadm control --reload-rules
sudo udevadm trigger
```

For serial interfaces, add your account to the `dialout` group:

```bash
sudo usermod -aG dialout "$USER"
```

Log out and log back in (or restart Ubuntu) for the group change to take effect. When a board is available, reconnect it and use `lsusb` to check that it is detected. Do not launch Visual Studio Code or PlatformIO with `sudo` to bypass USB permission problems.

If you are using VMware, the USB device must also be connected to the Ubuntu guest rather than to the host operating system. The board does not need to be connected for Lab 0.

<!-- TODO: validate these rules with the physical Nexys A7 (including programming the bitstream and debugging via JTAG); determine whether the Digilent driver bundle/install_drivers script from the previous guide is additionally required on Ubuntu 24.04, and include the exact tested steps and driver files if so. The rules above are the standard PlatformIO setup, not yet a validated combination for this board. -->

## 8. Final checks

Check that the two course directories are present:

```bash
ls ~/RVfpgaRipes_Sources
ls ~/RVfpgaRipes_Sources/RVfpga/Projects
```

Check that Ripes and Visual Studio Code open correctly, that PlatformIO has initialized, and that your project compiles successfully.

Return to [Lab 0 - Environment Setup](README.md#final-checks) and complete the final checks. You are now ready for Lab 1.

## Appendix: Rebuilding the RVfpga simulators (optional)

This section is for users who wish to modify or rebuild the simulators. It is not required to complete Lab 0 when using the supplied executables.

The updated RVfpga simulator sources are intended to support the Verilator version provided by Ubuntu 24.04. In the ViDBo and Pipeline simulator Makefiles, the following option was required when building with Verilator 5.020:

```makefile
VERILATOR_OPTIONS = -Wno-fatal --no-timing
```

The original Ubuntu 22.04 ViDBo binary requires `libwebsockets.so.16`, whereas Ubuntu 24.04 provides `libwebsockets.so.19`. Rebuilding with the installed development libraries resolves the incompatible dependency. The Pipeline simulator also needs `libgtk-3-dev`. Both packages and Verilator are already installed in Step 3.

When rebuilding either simulator, open the corresponding source directory inside `RVfpga`, inspect its Makefile, preserve the supplied executable, and run `make` (use `make clean` first if stale build files are present). The updated simulator executable can then be selected in the relevant `platformio.ini` file. Do not substitute incompatible system libraries or create symbolic links between library versions in an attempt to run old binaries.

<!-- TODO: document the exact final source directories, filenames, make commands and configuration entries once the distributed package has been assembled and rebuilt on Ubuntu 24.04. -->
