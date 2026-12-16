---
title: "4.2 Building Petalinux for Microblaze"
---

In this section, we are going to build a custom Linux image using the Vivado XSA. The software that will be used are the Petalinux Tools 2025.2.

<script src="./static/step-navigation.js"></script>
<link rel="stylesheet" href="./static/step-navigation.css" />

<div class="step-container">

<div class="step active" data-step="1">
<h2>Set Up Petalinux Project</h2>

1. Connect to the Linux VM through *Windows Remote Desktop* application using the IP address and the username and password provided by the teacher.
2. Open a terminal in Linux and run the script that configures the environment for Petalinux building commands.

```shell
source /opt/petalinuxTools/2025.2/settings.sh
```

3. Create the Petalinux project. This project will be the center of all the changes made in the software for building the Linux platform and software that comes with it.

```shell
petalinux-create project --template microblaze --name linux_mb_2025_2
cd linux_mb_2025_2
```

> [!note] New command syntax
> Since PetaLinux 2024.x the commands use subcommands (`petalinux-create project`, `petalinux-create apps`, `petalinux-package boot`...). The old syntax with `-t project` is no longer used in this guide.

> [!question] Question 8
> What options are there for the template argument?
> Check UG1144 Petalinux Tools Reference Guide.
</div>

<div class="step" data-step="2">
<h2>Load Hardware and Configure sstate Cache</h2>

4. We have to tell Petalinux which hardware we have so that the correct software and drivers components are built. As the in the FPGA we can include any hardware that our imagination (and our Verilog coding skills) allow us, Petalinux Tools need to know exactly what we included and what not.

```shell
petalinux-config --get-hw-description <folder where the xsa was copied> --silentconfig
```

5. Now, we are changing the sstate-cache directory which Yocto uses for this project. Run the following command and go to *Yocto Settings > Network sstate feeds URL*

```shell
petalinux-config
```

![alt text](<img/Network SState.png>)

6. Change the content of the textbox to: *http://hyperk1.i3m.upv.es/sstate-cache-microblaze/sstate-cache*

![alt text](img/NetworkSstateText.png)

> [!info] What is sstate cache? (From Yocto Wiki)
> To speed up the build process, sstate provides a cache mechanism, where sstate files from server can be reused to avoid build from scratch if the producer and consumer of the sstate have the same environment. With perfect case, we can achieve more than 80% time decreasing.
</div>

<div class="step" data-step="3">
<h2>Configure Linux Kernel</h2>

7. There is one hardware added: the Ethernet link that requires additional drivers because there is a PHY chip in the board that negotiates the link. This is a Realtek chip that has their own set of drivers.
Run the following command to enter into the kernel customization menu:

```shell
petalinux-config -c kernel
```

![alt text](img/genesys2_ethernet.png)

8. You will be presented with a Kconfig menu that allows to configure every single part of the Linux kernel, to tune it to the developer needs. Go to the corresponding section by using the arrow keys and the *Enter* key and check the Realtek PHY support using the *y* key:

```
> Device Drivers > Network device support > PHY Device support and infrastructure
```

![alt text](img/kernelrealtek.png)
</div>

<div class="step" data-step="4">
<h2>Configure Boot Flow Offsets</h2>

Let's analyze the boot flow. Petalinux will boot from the QSPI flash, using the bootflow that we saw in the slides. For that it will need several files and each one of them must be in a specific offset that we are configuring the Petalinux boot flow to find that file. To configure those offsets the following steps must be made:

9. Go to the main Petalinux configuration screen:

```shell
petalinux-config
```

10. Navigate through the menu to the qspi offset section:

```shell
 → Subsystem Hardware Settings → Flash Settings
```

11. Configure the offset using the following options:
![alt text](img/QSPIOffsets.png)

> [!question] Question 9
> What does each partition represent? Fill the table below.
> How is the required size of each partition computed?

| Partition    | Size     | Description |
|--------------|----------|-------------|
| spi0-fpga    | 0xB00000 |             |
| spi0-boot    | 0xA0000  |             |
| spi0-bootenv | 0x20000  |             |
| spi0-kernel  | 0xC00000 |             |
</div>

<div class="step" data-step="5">
<h2>Configure the U-Boot Boot Script</h2>

The second stage bootloader, U-Boot, uses a boot script (`boot.scr`) to know where the Linux image is stored and how to start it. In PetaLinux 2025.2 the default boot script settings must be adapted to our QSPI layout.

12. Open the U-Boot configuration menu:

```shell
petalinux-config -c u-boot
```

13. Navigate to the boot script offset option:

```
→ MicroBlaze architecture → Boot script offset
```

14. Set it to `0x1F00000` and save the configuration.

![U-Boot menuconfig, MicroBlaze architecture → Boot script offset set to 0x1F00000](img/2025_2_uboot_bootscript.png)

> [!info]
> When packaged, the boot script (`boot.scr`) is written in the QSPI flash at offset `0x1F00000`, after the kernel partition. U-Boot reads it from that offset at start-up and runs the commands inside it to load and boot the Linux image (`image.ub`). If both offsets do not match, U-Boot will not find the script and Linux will not boot.
</div>

<div class="step" data-step="6">
<h2>Edit Device Tree for Realtek PHY</h2>

Including a new driver means that we need to configure it. This is done through the device tree, as explained in the theory slides. For this lab session we are going to configure the Realtek PHY included in the Genesys 2:

15. In the project folder, go to `project-spec/meta-user/recipes-bsp/device-tree/files`.
16. Open the *system-user.dtsi* file.
17. Add the following lines of text to the file:

```dts
&axi_ethernet_0 {
    phy-handle = <&phy0>;
    axi_ethernet_0_mdio: mdio {
        #address-cells = <1>;
        #size-cells = <0>;
        phy0: ethernet-phy@0 {
            device_type = "ethernet-phy";
            compatible = "ethernet-phy-id001c.c915";
            reg = <1>;
        };
    };
};
```

> [!question] Question 10
> What does the compatible property and the reg property represent?

> [!question] Question 11
> Where can you get the information of what to write in the compatible and the reg property?

18. Build just the device-tree to check for any Syntax Errors that might have been committed.

```shell
petalinux-build -c device-tree
```

> [!info]
> The command in the previous step builds just the device-tree component, through the -c parameter.
</div>

<div class="step" data-step="7">
<h2>Build and Package the Image</h2>

The project is completely configured. Now let's build an image and flash it into the Genesys 2 board.

19. The command for building Petalinux images is `petalinux-build`. It takes very long to run so we are going to use a prebuilt image.
20. For completeness, there is another command, called `petalinux-package`, that takes all the outputs from the previous one and puts it inside an MCS (Memory Configuration System) file. This file is used to initialize the QSPI flash inside the Genesys 2 board with all the required files for booting Linux:

```shell
petalinux-package boot --fpga --u-boot --kernel --format MCS --force
```

The generated file is `images/linux/system.mcs`. It contains the bitstream with the bootloader (`download.bit`), U-Boot (`u-boot-s.bin`), the Linux image (`image.ub`) and the boot script (`boot.scr`), each one at its own offset in the flash.

![alt text](img/MCSForm.png)

> [!question] Question 12
> Open the MCS with a text editor. What do you find inside?
</div>

<div class="step" data-step="8">
<h2>Program the QSPI Flash</h2>

21. Open Vivado 2025.2 and go to Hardware Manager.
22. Click on Open Target -> Auto Connect.
![alt text](img/Vivado_1.png)
23. Right click on the FPGA device found (xc7k325t) and click on *Add Configuration Memory Device*.
![alt text](img/Vivado_2.png)
24. In the window, select the correct memory device: *s25fl256xxxxxx0*.
![alt text](img/Vivado_3.png)
25. Click OK and say Yes to the message prompting you to program the memory device.
![alt text](img/Vivado_4.png)
26. Check the MCS option in the next window and add the prebuilt MCS file (`system.mcs`) that you have to download from PoliformaT.
![alt text](img/Vivado_5.png)
27. Click OK and wait for the device to be programmed.
</div>

<div class="step" data-step="9">
<h2>Boot and Validate Petalinux</h2>

28. Once programmed, open Putty and select the serial terminal with the following options:
- Serial Line: COMx (check in Windows device manager)
- Speed: 115200
- Bits: 8
- Stop bits: 1
- Parity: None
- Flow Control: OFF

![alt text](img/SerialConfig.png)

29. Turn off and back on the board and wait for Petalinux to boot.

![Serial console: FS-BOOT loads U-Boot from the QSPI flash and U-Boot executes the boot script](img/2025_2_boot_console.png)

The boot log shows the whole boot flow: first FS-BOOT (running from the BlockRAMs) loads U-Boot from the flash, then U-Boot executes the boot script, which loads and starts the Linux kernel. After the kernel messages, the login prompt appears.

### Running some commands in Petalinux

Once in the login prompt, enter the `petalinux` user and then write a new password when asked by the system.

> [!question] Question 13
> Run the following commands and copy and paste the output:
> - `cat /proc/cpuinfo`
> - `cat /proc/meminfo`
> What kind of information does each one of these commands show?
</div>

<div class="navigation">
  <button id="prevBtn">Previous</button>
  <div class="step-indicator">
    <span><span id="currentStep">1</span> of <span id="totalSteps">9</span></span>
  </div>
  <button id="nextBtn">Next</button>
</div>

</div>

---

[Previous: Exercise 1](chapter-4-vivado-microblaze.md)
