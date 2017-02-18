# Intel Galileo setup

## Create a Galileo boot image
Directions are available for setting up a microSD card. This page is for Mac OS X, but it contains links to the similar pages for Windows or Linux. Only complete the first step, creating the boot image.
* <https://software.intel.com/en-us/get-started-galileo-mac>

On the Mac, the above documentation boils down to just the few steps shown below. If they aren't familiar to you, see the complete directions above.

* Download the Latest Yocto Poky Image from: <https://software.intel.com/galileo-image/latest>
* Insert a microSD card into an adapter and insert it into the SD card slot of your Mac
* From the Utilities folder in your Applications folder, open Terminal and issue these commands:
  * `cd ~/Downloads`
  * `unzip iot-devkit-prof-dev-image-galileo-20160606.zip`
  * `diskutil list`
    * Find the "/dev/disk[*NUMBER*]" entry that corresponds to the microSD card
    * Do NOT get this wrong or you will overwrite the data on your Mac!
  * `diskutil unmountDisk /dev/disk[NUMBER]`
    * If this fails, make sure you entered the correct disk number
  * `dd bs=8m if=iot-devkit-prof-dev-image-galileo-20160606.direct of=/dev/disk[NUMBER]`
    * This prompts for your password and takes around 5 minutes to complete
    * When finished, you will get a dialog about an unrecognized disk. Click "Ignore".
  * `diskutil eject /dev/disk[NUMBER]`

## Boot the Galileo

The instructions from Intel get very complicated at this stage, but many steps can be skipped.
