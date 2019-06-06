Delivery concept of the.wrong.

The product still consists of one router and one USB device.
The router is manufactured & pre-loaded with a customized OpenWrt firmware. This firmware contains the PirateBox box-installer mechanism, which is doing the following things:

- Mount a USB stick as soon as it becomes available
- Check if there is a .bin file in the folder `auto_flash`
- Reflash the firmware

It is likely, that the device keeps in a blinking loop. For the installation of the later firmware and packages, no internet connection is required.

***

For later installation we prepare a zip file, which contains the following folder

* install - Contains the packages to be installed later.
* auto_flash - Contains a new .bin file with more customization then in the factory image file.
* the.wrong - A Preloaded set of HTML/PHP and style files.

The workflow for installing the.wrong router is:

- Getting your device unpacked and powered
- Copy the install_the.wrong-complete.zip over to a fresh USB stick
- Unzip it directly into the USB stick, that you see the following folders
   * install
   * auto_flash
   * the.wrong
- Put the USB Stick to the device & wait.

???? Manual steps, which needs to be verified and possibly automated ????

- Done
