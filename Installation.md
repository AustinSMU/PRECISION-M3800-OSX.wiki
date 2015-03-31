1. Create an installation media manually by formatting an 8GB USB 2.0 MBR-formatted drive with a 200MB FAT32 and ~7GB hfs+ partition labeled install_osx. Install Clover for UEFI Booting to the FAT32 partition, selecting the OSXAptioFix2 (driver) and Bluemac (theme), and adding the HFSPlus driver (can be found in the clover\tools\driver46UEFI folder of my repository). Add RehabMan's branches of [FakeSMC](https://bitbucket.org/RehabMan/os-x-fakesmc-kozlek/downloads/RehabMan-FakeSMC-2015-0317.zip) and [VoodooPS2](https://bitbucket.org/RehabMan/os-x-voodoo-ps2-controller/downloads/RehabMan-Voodoo-2015-0223.zip) to the 'Other' kexts folder -these are the only kexts needed during installation.  Next, clone the base binaries to the the hfs+ partition:  

    1. ``mkdir /tmp/install_esd``    
    2. ``hdiutil attach "/Applications/Install OS X Yosemite.app/Contents/SharedSupport/InstallESD.dmg" -readonly -mountpoint /tmp/install_esd -nobrowse``    
    3. ``asr restore -source /tmp/install_esd/BaseSystem.dmg  -target /Volumes/install_osx -erase -format HFS+ -noprompt``  
    4. ``diskutil rename "OS X Base System" install_osx ``  
    5. ``rm /Volumes/install_osx/System/Installation/Packages``  
    6. ``cp -a /tmp/install_esd/Packages /Volumes/install_osx/System/Installation``  
    7. ``cp -a /tmp/install_esd/BaseSystem.dmg /tmp/install_esd/BaseSystem.chunklist /Volumes/install_osx``  
    8. ``hdiutil detach /tmp/install_esd``  
    9. ``rmdir /tmp/install_esd``  