> [!IMPORTANT]  
> **Prerequisites:**
>- :white_check_mark: Boot media (SD card with at least 32GB of storage) for Raspberry Pi 5 Board OS installation
>- :white_check_mark: Boot media (SSD Disc) for Raspberry Pi 5 Compute Module OS installation
#
1. Install latest version of Raspberry Pi Imager
	- [Download Raspberry Pi Imager](https://www.raspberrypi.com/software/)
	- Install the Raspberry Pi Imager debian package
        
2. Download Raspberry Pi OS Image that is currently supported by Framos drivers
    - Check [Supported Raspberry Pi OS versions and Framos branch compatibility](https://github.com/framosimaging/framos-rpi-drivers?tab=readme-ov-file#supported-raspberry-pi-os-versions-and-framos-branch-compatibility)
    
3. Flashing

	3.1 (RPI 5 Board) Insert the Boot media (SD card) into the Host machine and format the Boot media (SD card)

		1. Open Raspberry Pi Imager
		2. For "Operating System", select "Erase"
		3. For "Storage", select boot media (SD card) and click "Next"

	3.2 (RPI 5 Compute Module) To flash a compute module you can follow [Detailed Instructions on RPi Documentation](https://www.raspberrypi.com/documentation/computers/compute-module.html#flash-compute-module-emmc). Here is a quick summary
	
		1. Insert SSD disk to M2 slot
		2. Connect Compute module to IO board
		3. Connect jumper on J2 (*nrpi_BOOT*) on the IO board
		4. Connect USB cable to the host
		5. Install rpiboot depending on your platform

4. Flash Raspberry Pi OS to the boot media (SD card for RPI 5 Board or EMMC for Compute Module)
	1. For "Raspberry Pi device", select one of the [Supported Raspberry Pi models](https://github.com/framosimaging/framos-rpi-drivers?tab=readme-ov-file#supported-raspberry-pi-models)
	2. For "Operating System", select "Use Custom" and locate downloaded Image
	3. For "Storage", select your boot media (SD card, EMMC) and click "Next"

5. In a popup, Imager will ask you to apply OS customisation
	1. In OS customization under "GENERAL" tab set desired username and password
	2. Under "SERVICES" tab enable SSH if necessary

> [!WARNING]
> - **First Boot: Compute module** Remove the jumper from J2 to boot
> - **First Boot:** When the Raspberry Pi [configuration wizard](https://www.raspberrypi.com/documentation/computers/getting-started.html#configuration-on-first-boot) appears, **skip the option to update the operating system and software.**
> - **After Boot:** **Do not** run sudo apt upgrade or sudo apt full-upgrade, as these commands will update the kernel, libcamera and other dependencies.


For more details, you can refer to [Raspberry Pi - install an operating system](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system)