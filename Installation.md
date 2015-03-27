1. Create an installation media manually by formatting an 8GB USB 2.0 MBR-formatted drive with a 200MB FAT32 and ~7GB hfs+ partition labeled install_osx. Install Clover for UEFI Booting to the FAT32 partition, adding the OSXAptioFix and HFSPlus drivers to the defaults. Add RehabMan's branches of FakeSMC and VoodooPS2 to the 'Other' kexts folder -these are the only kexts needed during installation.  Next, clone the base binaries to the the hfs+ partition:  

    ``mkdir /tmp/install_esd``  
    ``hdiutil attach "/Applications/Install OS X Yosemite.app/Contents/SharedSupport/InstallESD.dmg" -readonly -mountpoint /tmp/install_esd -nobrowse``  
    ``asr restore -source /tmp/install_esd/BaseSystem.dmg  -target /Volumes/install_osx -erase -format HFS+ -noprompt``  
    ``diskutil rename "OS X Base System" install_osx ``  
    ``rm /Volumes/install_osx/System/Installation/Packages``  
    ``cp -a /tmp/install_esd/Packages /Volumes/install_osx/System/Installation``  
    ``cp -a /tmp/install_esd/BaseSystem.dmg /tmp/install_esd/BaseSystem.chunklist /Volumes/install_osx``  
    ``hdiutil detach /tmp/install_esd``  
    ``rmdir /tmp/install_esd``  