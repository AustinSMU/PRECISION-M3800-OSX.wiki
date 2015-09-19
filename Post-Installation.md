#### Preparation
First, a bit of preparation before rebooting after the installation:
##### Add the following to a USB stick:  
* [Clover](http://sourceforge.net/projects/cloverefiboot/files/latest/download) installer.  
* [Command line tools](https://developer.apple.com/downloads/index.action?=command%20line%20tools#) for OSX 10.10 (Apple ID login required)
* [Driver](http://www.drivers-download.com/Drv/SMSC/LAN7500/MACOSX.zip) for your USB-to-Ethernet adapter to a USB drive.
* A git clone of my PRECISION-M3800-OSX repository*:  
    * Open Terminal.  
    * ``cd ~/Documents``  
    * ``git clone https://www.github.com/AustinSMU/PRECISION-M3800-OSX.git``  
  
*Note: If you don't have the ability to provide an internet connection via ethernet, or by tethering your mobile device via USB, you will additionally need to run the update shell command to initialize the external git submodules (see below). Also, M3800's with an Intel Wireless-AC 7260 will need to be replaced with a Dell DW1560 (Broadcom 94352Z) if you want to utilize an internal wireless adapter. To my knowledge, this is the only m.2/ngff wireless card that is supported in OSX.  

#### After rebooting from the installation:   
* You will have to use your installation USB for the first boot into OSX.  
* While at the Clover boot menu, before selecting your newly created OSX volume, press F4 to dump your ACPI tables to the EFI/CLOVER/ACPI/origin folder on the "EFI" partition of the USB.  
* Install the command line tools and driver for the ethernet adapter.  
* Provide internet connectivity.  
* Open Terminal.  

##### Apple CoreStorage
You first need to confirm whether or not your disk was converted to Apple CoreStorage during installation:  
* ``diskutil corestorage list``  
If you receive any output indicating logical volume group, family, etc. - you must revert the disk back to its original format. Use the UUID of the logical volume (if applicable) containing your OSX installation:  
* ``sudo diskutil corestorage revert <logicalvolumeUUID>``  
* Reboot and continue.   

#### 
The following commands will mount the "EFI" partition of your installation USB, copy your ACPI tables (F4 Clover dump) to the DSDT/raw folder, decompile/patch/recompile them (with SSDT-rmne for null ethernet injection, and SSDT-pr for power management based on which i7-47x2 processor you have), patch IOKit to unlock the pixel clock for full resolution of the QHD+ display, install audio kexts for the ALC668 codec, and run KextUtility to rebuild the kext cache:  
* ``git clone https://www.github.com/AustinSMU/PRECISION-M3800-OSX.git``  
* ``diskutil list``* (to find the name of your installation USB e.g., /dev/disk1s1)  
* ``diskutil mount /dev/disk1s1``*  
* ``sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/DSDT.aml ~/PRECISION-M3800-OSX/DSDT/raw/``  
* ``sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/SSDT* ~/PRECISION-M3800-OSX/DSDT/raw/``  
* ``sudo umount /dev/disk1s1``    
* ``cd ~/PRECISION-M3800-OSX``  
* ``./DELLM3800.sh --update``  
* ``./DELLM3800.sh --decompile-dsdt``  
* ``./DELLM3800.sh --patch-dsdt``  
* ``./DELLM3800.sh --compile-dsdt``  
* ``./DELLM3800.sh --patch-iokit``         
* ``./DELLM3800.sh --patch-hda``      
* ``open ./tools/Kext\ Utility.app``  

*Note: These steps can be ignored if your USB "EFI" partition containing your tables from the F4 Clover dump is already mounted.  

Install clover with the following options:  
* Install Clover for UEFI Booting Only (Install Clover to the EFI is automatically selected)  
* Theme: Bluemac   
* drivers64UEFI: OSXAptioFix2   
* Install RC scripts to target volume  
* Preference Pane  

Now, you need to mount the hidden EFI partition of your HDD (NOT the installation USB), replace the "CLOVER" folder on it with the one located in your clone of my repository, and then copy the patched tables from the DSDT/compiled folder to the EFI/EFI/CLOVER/ACPI/patched folder*:
* ``sudo mkdir /Volumes/EFI``  
* ``sudo mount -t msdos /dev/disk0s1 /Volumes/EFI``  
* ``sudo rm -R /Volumes/EFI/EFI/CLOVER``  
* ``sudo cp -R ~/PRECISION-M3800-OSX/CLOVER /Volumes/EFI/EFI/``  
* ``sudo cp -R ~/PRECISION-M3800-OSX/DSDT/compiled/ /Volumes/EFI/EFI/CLOVER/ACPI/patched``  

*Note: If you are having graphics issues, such as non-full acceleration (IntelHDGraphics5000/IntelFramebufferAzul kexts not loaded) or non-QE/CI (switching System Preferences -> Accessibility -> Display -> Reduce Transparency does not cause a noticeable visual change in your menu bars), try using the CLOVER-ALT folder (perhaps on a USB). Make sure to remove the "-ALT" from "CLOVER-ALT" once you've copied it either to your HDD/USB EFI partition. For some reason, some hardware setups do not like the 0x0a260006 ig-platform-id, and this alternate folder reverts back to 0x0a2e0008 with a modified framebuffer patch that was used in 10.10.0-10.10.1. You will also need to remove any of the FakePCIID kexts in System/Library/Extensions, and run KextUtility to the rebuild the kext cache.   

Remove/eject/unmount any available drives, including USB.

If you followed these instructions exactly, and I do mean **exactly**, you will reboot into a fully graphics-accelerated desktop with sound (after sleep-wake, reboot cycle), brightness control, WiFi, USB 3.0, HDMI, DisplayPort and WebCam support. For now, the only hardware that is non-functional in OSX is the media card reader. The only other unresolved issue is that once the webcam is activated, the light remains on until reboot or shutdown and there are some hot-plugging issues with HDMI/DisplayPort. 

Install [UPDD](http://touch-base.com/download.asp) for exceptional touchscreen support, as well as slight power management benefits.  
Install [DisplayLink](http://www.displaylink.com/support/mac_downloads.php) if you have the USB 3.0 Docking Station.  