Target build refers to the process of compiling Linux kernel Image, kernel modules, device trees or custom applications, directly on the Raspberry Pi hardware. Raspberry Pi acts as the target device, where the compilation process is executed. This method eliminates the need for a host machine, enabling native compilation on the Raspberry Pi itself.

#
> [!IMPORTANT]  
> **Prerequisites:**
> - :white_check_mark: Boot media (SD card with at least 32GB of storage) for Raspberry Pi OS installation
> - :white_check_mark: Clean installation of Raspberry Pi OS (64-bit) as described in [Install Raspberry Pi OS](https://github.com/framosimaging/framos-rpi-drivers/wiki/Install-Raspberry-Pi-OS-(64%E2%80%90bit))
#

> [!NOTE]
> All steps below are to be performed on the Raspberry Pi.
#

1. Clone the source code of the Framos Raspberry Pi drivers to the Home directory on the Raspberry Pi:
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
    - "framos-rpi-drivers branch" for desired Raspberry Pi OS can be found at [Supported Raspberry Pi OS versions and Framos branch compatibility](https://github.com/framosimaging/framos-rpi-drivers?tab=readme-ov-file#supported-raspberry-pi-os-versions-and-framos-branch-compatibility)
    
2. Compile kernel modules and device tree overlays
    ```		
    cd ~/framos-rpi-drivers/build
    
    source target_build.sh
    
    build_all
    ```
    
3. Install kernel modules and device tree overlays
    ```		
    install_all
    ```

## Add camera to config.txt

The config. txt file is used to configure boot and hardware configuration on Raspberry Pi.

Instead of the BIOS found on a conventional PC, Raspberry Pi devices use a configuration file called config.txt. The GPU reads config.txt before the ARM CPU and Linux initialize. Raspberry Pi OS looks for this file in the boot partition, located at /boot/firmware/.

For more details, you can refer to [Raspberry Pi - What is config.txt?](https://www.raspberrypi.com/documentation/computers/config_txt.html#what-is-config-txt)

For camera1 configuration on Compute Module fit two jumpers on J6 per the board’s written instructions as described [in RPi documentation.](https://www.raspberrypi.com/documentation/computers/compute-module.html#attach-a-camera-module)



#
> [!WARNING]
> Connect the Framos Sensor Module to the Raspberry Pi.
> - :warning: **Before connecting the Framos sensor module to the Raspberry Pi, ensure that the power supply is physically disconnected. Connecting the sensor module while the Raspberry Pi is connected to the power supply may cause permanent damage to the sensor module.
This issue occurs because the Raspberry Pi continues to supply 3.3V to the sensor module, even when it is powered off!** :warning:
#

- Modify config.txt and add the camera configuration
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
        - **Example:** Sony IMX678 on CAM/DISP 1 connector on RPI5 Board
         ```
        dtoverlay=fr_imx678,cam1
        ```
        - **Example:** Sony IMX678 on CAM/DISP 1 connector on RPI5 Compute module
         ```
        dtoverlay=fr_imx678,cam1-compute
        ```
        - **Multiple cameras example:** Sony IMX678 on CAM/DISP 0 connector and IMX900 on CAM/DISP 1 connector
         ```
        dtoverlay=fr_imx678,cam0
        dtoverlay=fr_imx900,cam1
        ```
         - **GMSL technology example:** Sony IMX678 on CAM/DISP 0 connector (RPI 5 Board and Compute Module)
         ```
        dtoverlay=fr_imx678,cam0-gmsl
        ```
	- **GMSL technology example:** Sony IMX678 on CAM/DISP 1 connector RPI 5 Compute Module
         ```
        dtoverlay=fr_imx678,cam1-compute-gmsl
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
