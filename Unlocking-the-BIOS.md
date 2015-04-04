1. Make sure you are currently running the most current Dell M3800 [A07/A08 Bios](http://downloads.del...1/M3800-A07.exe).  

2. You'll also need the following tools:

    [AMI Flash Utility](http://www.ami.com/download-license-agreement/?DownloadFile=AMIBIOS_and_Aptio_AMI_Firmware_Update_Utility.zip)  
    [UEFITool](https://github.com/LongSoft/UEFITool/releases/download/0.20.4/UEFIExtract_0.4.4_win.7z)  
    [HexEdit](https://www.box.com/s/6afe2f5253e1a0d2f943)  

3. Use AFUWin64 by navigating to Aptio\afuwin\64\afuwin.zip, and save your current bios to a ROM file.  

4. Open the dumped bios in UEFITool, expand the sections one-by-one and scroll down until you find setup in the Text column.  

5. Right click on the Compressed Section just below the DXE Dependency Section, and select Extract body, save this as setup.bin (~474 kbytes).  

6. Next open setup.bin in hex editor and search for 01 01 00 01 01 01 01 00 00 00.  

7. Change the last three 00 to 01 so that you now have 01 01 00 01 01 01 01 01 01 01 and save as setup_patched.bin.  

8. Go back to UEFITool and right-click the section you just extracted and select Replace body, select setup_patched.bin for replacement, and then save the resulting ROM file to bios_patched.bin.  

9. Open a command prompt with administrative rights and execute: afuwinx64 bios_patched.bin /GAN. Reboot, and enter the bios setup via F2 and verify you have the new unlocked menus.  