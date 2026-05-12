Cross Compilation for Raspberry Pi is the process of building source code on a host machine with a different architecture (usually x86). This involves using a cross-compiler, a special tool that generates executable code for the Raspberry Pi's ARM architecture.

For more details, you can refer to [Raspberry Pi - Build the kernel](https://www.raspberrypi.com/documentation/computers/linux_kernel.html#building)
#
> [!IMPORTANT]  
> **Prerequisites:**
> - :white_check_mark: Installed Ubuntu 22.04 OS on Host System.
> - :white_check_mark: Boot media (SD card with at least 32GB of storage) for Raspberry Pi OS installation
> - :white_check_mark: Clean installation of Raspberry Pi OS (64-bit) as described in [Install Raspberry Pi OS](https://github.com/framosimaging/framos-rpi-drivers/wiki/Install-Raspberry-Pi-OS-(64%E2%80%90bit))
>
> :warning: Raspberry Pi Imager ejects the boot media (SD card) from the Host machine after flashing. Make sure you physically unplug the boot media (SD card) from Host and plug it back in.
> :warning: For Compute Module use target build 

After plugging in the boot media, Host should automatically mount boot media device as "rootfs" and "bootfs". 
Check the mounted filesystems with `findmnt` command and make sure `/media/USERNAME/rootfs` and `/media/USERNAME/bootfs` are listed.
#
1. Install Git on your device, if you don’t already have it

    ```
    sudo apt install git
    ```

2. To build the sources for cross-compilation, install the required dependencies
    ```
    sudo apt install bc bison flex libssl-dev make libc6-dev libncurses5-dev
    sudo apt install crossbuild-essential-arm64
    ```
    
3. Clone the source code of the Raspberry Pi kernel
    ```		
    cd ~
    git clone https://github.com/raspberrypi/linux
    cd ~/linux
    ```
    - Checkout to correct "Linux source tag" for desired Raspberry Pi OS.
        - **Example:** For Raspberry Pi OS (64-bit) 2025-11-24 checkout to Linux source tag stable_20250916
            ```
            git checkout stable_20250916
            ```
	- "Linux source tag" for desired Raspberry Pi OS can be found at [Supported Raspberry Pi OS versions and Framos branch compatibility](https://github.com/framosimaging/framos-rpi-drivers#supported-raspberry-pi-os-versions-and-framos-branch-compatibility)

4. Clone the source code of the Framos Raspberry Pi drivers
    ```		
    cd ~
    git clone https://github.com/framosimaging/framos-rpi-drivers
    cd ~/framos-rpi-drivers
    ```
    - Checkout to correct "framos-rpi-drivers branch" for desired Raspberry Pi OS.
        - **Example:** For Raspberry Pi OS (64-bit) 2025-11-24 checkout to framos-rpi-drivers branch framos_20250916
            ```
            git checkout framos_20250916
            ```
    - "framos-rpi-drivers branch" for desired Raspberry Pi OS can be found at [Supported Raspberry Pi OS versions and Framos branch compatibility](https://github.com/framosimaging/framos-rpi-drivers#supported-raspberry-pi-os-versions-and-framos-branch-compatibility)
    
5. Export full path of the Raspberry Pi kernel source code
    ```
    export LINUX_DIR=<install_path>
    ```
    - **Example:** `export LINUX_DIR=~/linux`
    
6. Copy and replace Raspberry Pi source files & folders with Framos modified files & folders from github
        
    ```
    cp -r ~/framos-rpi-drivers/configs/* $LINUX_DIR/arch/arm64/configs/.
    cp -r ~/framos-rpi-drivers/overlays/* $LINUX_DIR/arch/arm64/boot/dts/overlays/.
    cp -r ~/framos-rpi-drivers/drivers/* $LINUX_DIR/drivers/media/i2c/.
    ```
    
7. Copy script for building to $LINUX_DIR path
   ```
   cp ~/framos-rpi-drivers/build/cross-compile_build.sh $LINUX_DIR
   ```
   
8. Cross-compile kernel image, kernel modules and device tree overlays
    ```
    cd $LINUX_DIR
    
    source cross-compile_build.sh
    build_all
    ```
    
9. Install kernel modules and device tree overlays to the Raspberry Pi Boot media (SD card)
    ```
    install_all
    ```
    **NOTE:** If you receive the error message "Can't find Raspberry Pi boot media", make sure the boot media (SD card) is flashed with Raspberry Pi OS and connected to the Host. Check the mounted filesystems with `findmnt` command and ensure that `/media/USERNAME/rootfs` and `/media/USERNAME/bootfs` are listed.

10. Insert the Raspberry Pi boot media (SD card) into the Raspberry Pi


## Add camera to config.txt

The config. txt file is used to configure boot and hardware configuration on Raspberry Pi.

Instead of the BIOS found on a conventional PC, Raspberry Pi devices use a configuration file called config.txt. The GPU reads config.txt before the ARM CPU and Linux initialise. Raspberry Pi OS looks for this file in the boot partition, located at /boot/firmware/.

For more details, you can refer to [Raspberry Pi - What is config.txt?](https://www.raspberrypi.com/documentation/computers/config_txt.html#what-is-config-txt)

#
> [!WARNING]
> Connect the Framos Sensor Module to the Raspberry Pi.
> - :warning: **Before connecting the Framos sensor module to the Raspberry Pi, ensure that the power supply is physically disconnected. Connecting the sensor module while the Raspberry Pi is connected to the power supply may cause permanent damage to the sensor module.
This issue occurs because the Raspberry Pi continues to supply 3.3V to the sensor module, even when it is powered off!** :warning:
#

- Boot Raspberry Pi, modify config.txt and add the camera configuration
    ```
    sudo nano /boot/firmware/config.txt
    ```
    - Find and uncomment dtparam=i2c_arm=on to enable i2c communication
         ```
        dtparam=i2c_arm=on
        ```
    - Find and set camera_auto_detect to 0
         ```
        camera_auto_detect=0
        ```
    - Add overlay to enable desired camera model and configuration
        - **Example:** Sony IMX678 on CAM/DISP 0 connector
         ```
        dtoverlay=fr_imx678,cam0
        ```
        - **Example:** Sony IMX678 on CAM/DISP 1 connector
         ```
        dtoverlay=fr_imx678,cam1
        ```
        - **Multiple cameras example:** Sony IMX678 on CAM/DISP 0 connector and IMX900 on CAM/DISP 1 connector
         ```
        dtoverlay=fr_imx678,cam0
        dtoverlay=fr_imx900,cam1
        ```
         - **GMSL technology example:** Sony IMX678 on CAM/DISP 0 connector
         ```
        dtoverlay=fr_imx678,cam0-gmsl
        ```
         - **Multiple cameras GMSL technology example:** Sony IMX678 on CAM/DISP 0 connector and IMX900 on CAM/DISP 1 connector
         ```
        dtoverlay=fr_imx678,cam0-gmsl
        dtoverlay=fr_imx900,cam1-gmsl
        ```

- Save file by pressing Ctrl + s and close by pressing Ctrl + x

#
> [!IMPORTANT]
> **Reboot Raspberry Pi**
#

After reboot, check with `dmesg` command if the driver is loaded properly.      
- **Example** for the Sony IMX678:
 ```
sudo dmesg | grep "Detected imx678 sensor"
```
The output message should be similar to the message shown below:
 ```
[    2.906420] fr_imx678 4-001a: Detected imx678 sensor
```

#
> [!NOTE]
> The image sensor detection might fail. This issue occurs because the Raspberry Pi continues to supply 3.3V to the sensor module even when it is powered off. To resolve this, disconnect the power supply from the Raspberry Pi, then reconnect it while ensuring that the Framos sensor module hardware is already connected.