First a bit of housekeeping...

Prepare a USB drive with [Clover](http://sourceforge.net/projects/cloverefiboot/files/latest/download), [command line tools](https://developer.apple.com/downloads/index.action?=command%20line%20tools#) for OSX 10.10 (Apple ID login required), and the [driver](http://www.drivers-download.com/Drv/SMSC/LAN7500/MACOSX.zip) for your USB-to-Ethernet adapter. If you don't have the ability to share an Ethernet connection from another device or tether your mobile device via USB, you will additionally need to copy a clone of my repository after running the update shell command (see below).
 
* You will have to use your installation USB for the first boot into OSX after installation.  
* While at the Clover Boot Menu, before selecting your newly created OSX volume, press F4 to dump your ACPI tables to the EFI/CLOVER/ACPI/origin folder on the "EFI" partition of the USB.  
* Install the command line tools and driver for the adapter. Connect the adapter and provide an Ethernet connection from another device, or tether your mobile device to provide an internet connection to the M3800*.

*Note: If you have the model with Intel Wireless-AC 7260, you will need to replace it if you want to utilize internal, vs. USB, wireless. To my knowledge, Broadcom 94352Z is the only m.2/ngff card that is supported in OSX thus far. 

Open Terminal.  

You first need to confirm whether or not your disk was converted to Apple CoreStorage during installation. You can determine this by entering the following command:  
* ``diskutil corestorage list``  

If you receive any output indicating logical volume group, family, etc. - you must revert the disk back to its original format. Obtain the UUID of the logical volume containing your OSX installation, and enter:  
* ``sudo diskutil corestorage revert <logicalvolumeUUID>``  

Reboot and continue.   

Copy your ACPI tables (F4 Clover dump) from your installation USB to the DSDT/raw folder:      
* ``git clone https://www.github.com/AustinSMU/PRECISION-M3800-OSX.git``  
* ``diskutil list``* (to find the name of your installation USB e.g., /dev/disk1s1)  
* ``diskutil mount /dev/disk1s1``*  
* ``sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/DSDT.aml ~/PRECISION-M3800-OSX/DSDT/raw/``  
* ``sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/SSDT* ~/PRECISION-M3800-OSX/DSDT/raw/``  
* ``sudo umount /dev/disk1s1`` 

*Note: These steps can be ignored if your USB ``EFI`` partition containing your tables from the F4 Clover dump is already mounted.     

The following commands will decompile, patch and compile your ACPI tables, create SSDT-rmne for null Ethernet injection, detect whether you have the i7-4702/4712 processor, and create SSDT-pr for power management:  
* ``cd ~/PRECISION-M3800-OSX``  
* ``./DELLM3800.sh --update``  
* ``./DELLM3800.sh --decompile-dsdt``  
* ``./DELLM3800.sh --patch-dsdt``  
* ``./DELLM3800.sh --compile-dsdt``  

Install clover with the following options:  
* Install Clover for UEFI Booting Only (Install Clover to the EFI is automatically selected)  
* Theme: Bluemac   
* drivers64UEFI: OSXAptioFix2   
* Install RC scripts to target volume  
* Preference Pane  

Mount the hidden EFI partition of your HDD (NOT the installation USB), replace the CLOVER folder on it with the one located in your clone of my repository, and then copy the patched tables from the DSDT/compiled folder to the EFI/EFI/CLOVER/ACPI/patched folder*:

* ``sudo mkdir /Volumes/EFI``  
* ``sudo mount -t msdos /dev/disk0s1 /Volumes/EFI``  
* ``sudo rm -R /Volumes/EFI/EFI/CLOVER``  
* ``sudo cp -R ~/PRECISION-M3800-OSX/CLOVER /Volumes/EFI/EFI/``  
* ``sudo cp -R ~/PRECISION-M3800-OSX/DSDT/compiled/ /Volumes/EFI/EFI/CLOVER/ACPI/patched``  

*Note: If you are having graphics issues, such as non-full acceleration (IntelHDGraphics5000/IntelFramebufferAzul kexts not loaded) or non-QE/CI (switching System Prefrences -> Accessibility -> Display -> Reduce Transparency does not cause a noticeable visual change in your menu bars), try using the CLOVER-ALT folder (perhaps on a USB). Make sure to remove the "-ALT" from "CLOVER-ALT" once you've copied it either to your HDD/USB EFI partition. For some reason, some hardware setups do not like the 0x0a260006 ig-platform-id, and this alternate folder reverts back to 0x0a2e0008 with a modified framebuffer patch that was used in 10.10.0-10.10.1. You will also need to remove any of the FakePCIID kexts in System/Library/Extensions, and run KextUtility to the rebuild the kext cache.  

Patch IOKit to unlock the pixel clock, thus allowing full resolution of the QHD+ display:    
* ``./DELLM3800.sh --patch-iokit``    

Create a custom kext for ALC668 and install with CodecCommander:     
* ``./DELLM3800.sh --patch-hda``      

Run Kext Utility from the tools folder inside the repository to rebuild the kext cache and repair disk permissions.  
* ``open ./tools/Kext\ Utility.app`` 

Remove/eject/unmount any available drives, including USB.

If you followed these instructions exactly, and I do mean **exactly**, you will reboot into a fully graphics-accelerated desktop with sound (after sleep-wake, reboot cycle), brightness control, WiFi, USB 3.0, HDMI, DisplayPort and WebCam support. For now, the only hardware that is non-functional in OSX is the media card reader. The only other unresolved issue is that once the webcam is activated, the light remains on until reboot or shutdown and there are some hot-plugging issues with HDMI/DisplayPort. 

Install [UPDD](http://touch-base.com/download.asp) for exceptional touchscreen support, as well as slight power management benefits.  
Install [DisplayLink](http://www.displaylink.com/support/mac_downloads.php) if you have the USB 3.0 Docking Station.  