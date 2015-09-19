#### Preparation
First, a bit of preparation before rebooting after the installation:
##### Add The Following To A USB Stick  
* [Clover](http://sourceforge.net/projects/cloverefiboot/files/latest/download) installer.  
* [Command line tools](https://developer.apple.com/downloads/index.action?=command%20line%20tools#) for OSX 10.10 (Apple ID login required)
* [Driver](http://www.drivers-download.com/Drv/SMSC/LAN7500/MACOSX.zip) for the USB-to-Ethernet adapter to a USB drive.
* A git clone of my PRECISION-M3800-OSX repository*:  
    * Open Terminal.  
    * ``cd ~/Documents``  
    * ``git clone https://www.github.com/AustinSMU/PRECISION-M3800-OSX.git``  
  
*Note: If you don't have the ability to provide an internet connection via ethernet, or by tethering a mobile device via USB, you will additionally need to run the update shell command to initialize the external git submodules (see below). 

##### WiFi
M3800's with an Intel Wireless-AC 7260 will need to be replaced with a Dell DW1560 (Broadcom 94352Z) if you want to utilize an internal wireless adapter. To my knowledge, this is the only m.2/ngff wireless card that is supported in OSX.  

#### After Rebooting From Installation   
  
##### Dump ACPI Tables
* Use the installation USB to boot for the first time after installation completes.
* While at the Clover boot menu, before selecting the newly created OSX volume, press F4 to dump the ACPI tables to the "origin" folder on the EFI partition of the installation USB.  
    
##### Apple CoreStorage
* Open Terminal once you reach the desktop. Again, without graphics acceleration this will take several minutes. 
* ``diskutil corestorage list`` to confirm whether or not the disk was converted during installation.     
* ``sudo diskutil corestorage revert <logicalvolumeUUID>`` to revert the logical volume containing the OSX installation back to its original format (if applicable, as indicated by any output from the previous command containing "logical group/family/volume/etc.").  
* Reboot and continue.
   
##### Copy Dumped ACPI Tables
* Install the command line tools and driver for the ethernet adapter.  
* Provide internet connectivity.
* Open Terminal.   
* ``git clone https://www.github.com/AustinSMU/PRECISION-M3800-OSX.git`` or copy the repository from the USB you prepared if you don't have an internet connection.
* ``diskutil list`` to find the name of the installation USB (e.g., /dev/disk1s1).*  
* ``diskutil mount /dev/disk1s1`` to mount the EFI partition of the installation USB.*
* ``cd ~/`` to navigate to the home folder where the git clone was created.  
* ``sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/DSDT.aml ~/PRECISION-M3800-OSX/DSDT/raw/`` to copy the DSDT.  
* ``sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/SSDT* ~/PRECISION-M3800-OSX/DSDT/raw/`` to copy SSDT 0-15.  
* ``sudo umount /dev/disk1s1`` to unmount the EFI partition of the installation USB.  
 
*Note: These steps can be ignored if the EFI partition on the installation USB containing the tables from the F4 Clover dump is already mounted.

##### Patch ACPI Tables & System Files     
* Open Terminal.
* ``cd ~/PRECISION-M3800-OSX`` to navigate to the repository directory.  
* ``./DELLM3800.sh --update`` to update the repository files and initialize the external git submodules.  
* ``./DELLM3800.sh --decompile-dsdt`` to decompile the ACPI tables to the "raw" folder.  
* ``./DELLM3800.sh --patch-dsdt`` to patch the ACPI tables to the "decompiled" folder.  
* ``./DELLM3800.sh --compile-dsdt`` to recompile the ACPI tables to the "compiled" folder, along with SSDT-rmne for null ethernet injection and SSDT-pr for power management (based on which i7-47x2 processor you have).  
* ``./DELLM3800.sh --patch-iokit`` to unlock the pixel clock for full resolution of the QHD+ display.         
* ``./DELLM3800.sh --patch-hda`` to create a custom ALC668 audio kext and install with CodecCommander.        
* ``open ./tools/Kext\ Utility.app`` to rebuild the kext cache and repair disk permissions.   
  
##### Install Clover To Target Disk
Select the following options when prompted:  
* Install Clover for UEFI Booting Only (Install Clover to the EFI is automatically selected)  
* Theme: Bluemac   
* drivers64UEFI: OSXAptioFix2   
* Install RC scripts to target volume  
* Preference Pane  

##### Replace Clover Files & Copy Patched ACPI Tables
* ``sudo mkdir /Volumes/EFI`` to create a temporary mount point for the EFI.*   
* ``sudo mount -t msdos /dev/disk0s1 /Volumes/EFI`` to mount the EFI.*  
* ``sudo rm -R /Volumes/EFI/EFI/CLOVER`` to delete the existing Clover directory that was just created during installation.  
* ``sudo cp -R ~/PRECISION-M3800-OSX/CLOVER /Volumes/EFI/EFI/`` to copy the necessary Clover files from the repository to the EFI.   
* ``sudo cp -R ~/PRECISION-M3800-OSX/DSDT/compiled/ /Volumes/EFI/EFI/CLOVER/ACPI/patched`` to copy the patched ACPI tables from the "compiled" repository folder to the "patched" Clover folder on the EFI.
* Remove/eject/unmount any available drives, including USB.    

*Note: These steps can be ignored if the hidden EFI partition on the target disk is still mounted from the Clover installation.  

If you followed these instructions exactly, and I do mean **exactly**, you will reboot into a fully graphics-accelerated desktop with sound (after sleep-wake, reboot cycle), brightness control, WiFi, USB 3.0, HDMI, DisplayPort and WebCam support. For now, the only hardware that is non-functional in OSX is the media card reader. The only other unresolved issue is that once the webcam is activated, the light remains on until reboot or shutdown and there are some hot-plugging issues with HDMI/DisplayPort. 

#### Graphics Troubleshooting  
* Using KextWizard, determine if IntelHDGraphics5000.kext and IntelFramebufferAzul.kext are loaded after you boot to desktop. If both of these kexts are not loaded at boot, you do not have full graphics acceleration.
* Toggle System Preferences -> Accessibility -> Display -> Reduce Transparency. If it does not cause a noticeable change in the menu bars, QE/CI is not enabled. 
* Try using the CLOVER-ALT folder (perhaps on a USB). Make sure to remove the "-ALT" from "CLOVER-ALT" once you've copied it either to the HDD/USB EFI partition. Some hardware setups have trouble with the 0x0a260006 ig-platform-id, and this alternate folder reverts back to 0x0a2e0008 with a modified framebuffer patch that was used in 10.10.0-10.10.1.
* Remove any of the FakePCIID kexts in System/Library/Extensions, and run KextUtility to the rebuild the kext cache.
* Reboot.   

#### Touchscreen & Docking Station
* [UPDD](http://touch-base.com/download.asp) for exceptional touchscreen support, as well as slight power management benefits.  
* [DisplayLink](http://www.displaylink.com/support/mac_downloads.php) if you have the USB 3.0 Docking Station.  