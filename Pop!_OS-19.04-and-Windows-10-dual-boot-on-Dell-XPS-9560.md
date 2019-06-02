# Introduction

This article describes how to install Pop!_OS 19.04 and Windows 10 on fresh SSD. Reason for fresh installation, instead of shrinking Windows partition is that I bought new SSD few days ago.(Replaced 240 Hynix SSD). There are several parts in this article:

* Part I describes how to setup BIOS for dual boot installation
* Part II describes Windows installation
* Part III describes Linux installation
* Part IV describes post installation steps and some suggestions

I suggest you to back up your data, if you're doing a fresh install.

# Part I(_BIOS_)

Power up your laptop and press F2 while booting to enter BIOS configuration. Follow next steps to complete BIOS journey:
* _System configuration -> Sata Operation -> Select AHCI -> Don't select: "Check as Custom User Settings" -> Click OK_
* _Secure Boot -> Secure Boot Enable -> Select Disabled -> Click Yes -> Click Apply -> Don't select: "Check as Custom User Settings" -> Click OK_
* _General -> Advanced Boot Options -> Select Enable Legacy Option Rom's -> Click Apply -> Don't select: "Check as Custom User Settings" -> Click OK_
* _General -> Boot Sequence -> Select Legacy -> Click Apply -> Don't select: "Check as Custom User Settings" -> Click OK_

After these steps save settings and exit BIOS.



# Part II(_Windows Installation_):
I assume that you already have a USB with a fresh Windows 10 installation. If you don't have one refer to this [post](https://www.windowscentral.com/how-create-windows-10-usb-bootable-media-uefi-support).

Windows 10 EFI partition is smaller than 500MB (Windows usually alocate 200-300MB). In order to put Pop!_OS and Windows 10 on same EFI partition it's necessary to expand EFI partition. Probably you're wondering why should you put Pop!_OS and Windows 10 on same EFI partition. Why don't you use two separate partitions? 

_**Short answer:**_
Pop!_OS uses [systemd boot loader](https://www.phoronix.com/scan.php?page=news_item&px=Pop-OS-systemd-boot").

_**Long answer:**_
Like I already mentioned Pop!_OS uses systemd boot loader. Unlike GNU GRUB boot loader systemd can't see Windows 10, if Windows 10 is in different EFI partition. This means every time you turn your PC it will load preferred OS. (For e.g. preferred OS in BIOS is Windows 10 and every time you turn on your PC it will load Windows 10. If  you want to switch to Pop!_OS for example, you must enter BIOS and select Pop!_OS.) There is no systemd menu loaded to select preferred OS.
So in order to increase EFI partition size and to make partition for Windows 10 as well follow this post from [ctrl.blog](https://www.ctrl.blog/entry/how-to-esp-windows-setup.html). It briefly explains how to increase EFI partition size. 
