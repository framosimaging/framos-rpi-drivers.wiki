> [!IMPORTANT]  
> **Prerequisites:**
>- :white_check_mark: Installed Ubuntu 22.04 OS on Host System.
>- :white_check_mark: Boot media (SD card with at least 32GB of storage) for Raspberry Pi OS installation
#
1. Install latest version of Raspberry Pi Imager for Ubuntu
	- [Download  for Ubuntu x86](https://www.raspberrypi.com/software/) [[Direct Download]](https://downloads.raspberrypi.org/imager/imager_latest_amd64.deb)
	- Install the Raspberry Pi Imager debian package
		
    **NOTE:** We recommend not using `sudo apt install rpi-imager`. It can take several weeks to update the apt package to reflect the latest version.
        
2. Download Raspberry Pi OS Image that is currently supported by Framos drivers
    - Check [Supported Raspberry Pi OS versions and Framos branch compatibility](https://github.com/framosimaging/framos-rpi-drivers?tab=readme-ov-file#supported-raspberry-pi-os-versions-and-framos-branch-compatibility)
    
3. Insert the Boot media (SD card) into the Host machine and format the Boot meda (SD carad)
	1. Open Raspberry Pi Imager
	2. For "Operating System", select "Erase"
	3. For "Storage", select boot media (SD card) and click "Next"
    
4. Flash Raspberry Pi OS to the boot media (SD card)
	1. For "Raspberry Pi device", select one of the [Supported Raspberry Pi models](https://github.com/framosimaging/framos-rpi-drivers?tab=readme-ov-file#supported-raspberry-pi-models)
	2. For "Operating System", select "Use Custom" and locate downloaded Image
	3. For "Storage", select your boot meda (SD card) and click "Next"
    
For more details, you can refer to [Raspberry Pi - install an operating system](https://www.raspberrypi.com/documentation/computers/getting-started.html#installing-the-operating-system)