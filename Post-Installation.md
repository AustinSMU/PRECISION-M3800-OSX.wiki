While at the Clover boot menu, press F4 to dump your ACPI tables. Prepare a USB drive with a recent clover installation package and command line tools for 10.10. Boot into OSX, install the command line tools and then open terminal:

**Mount your EFI partition, and copy your ACPI tables to a clone of my repository:**
sudo mkdir /Volumes/EFI
sudo mount -t msdos /dev/disk0s1 /Volumes/EFI
git clone http://www.github.com/AustinSMU/PRECISION-M3800-OSX
sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/DSDT.aml ~/PRECISION-3800-OSX/DSDT/raw/
sudo cp /Volumes/EFI/EFI/CLOVER/ACPI/origin/SSDT* ~/PRECISION-M3800-OSX/DSDT/raw/
sudo umount /dev/disk0s1

**Patch your DSDT/SSDT's**
cd /PRECISION-M3800-OSX
./DELLM3800.sh --update
./DELLM3800.sh --decompile-dsdt
./DELLM3800.sh --patch-dsdt
./DELLM3800.sh --compile-dsdt

Install clover with UEFI, bluemac, OSXAptioFix2, RC scripts on target volume and the preference pane selected.
Delete VBoxHFS and replace it with the HFSPlus driver from your USB installer, and then copy the patched tables to your EFI:

sudo cp ~/PRECISION-M3800-OSX/DSDT/compiled/*.aml /Volumes/EFI/EFI/CLOVER/ACPI/patched/

Patch IOKit to unlock the pixel clock, thus allowing full resolution of the QHD+ display:
./DELLM3800.sh --patch-iokit

Create a custom kext for ALC668 and install along with CodecCommander: 
./DELLM3800.sh --patch-hda

Run Kext Utility from the 'tools' folder inside the repository to rebuild the kext cache and repair disk permissions. 