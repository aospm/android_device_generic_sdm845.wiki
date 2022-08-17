# Unlock bootloader

Instructions to unlock the bootloader are available at the [postmarketOS wiki](https://wiki.postmarketos.org/wiki/SHIFT_SHIFT6mq_(shift-axolotl)#Unlock_bootloader).

# Flash and boot AOSP images

```
fastboot --set-active=a

fastboot erase dtbo
fastboot erase misc

fastboot format:ext4 metadata
fastboot format:ext4 userdata

fastboot flash boot boot.img
fastboot flash super super.img

fastboot reboot
```

Once AOSP is booting, you can directly flash `boot` and `super` and do not need to repeat all the erase steps.