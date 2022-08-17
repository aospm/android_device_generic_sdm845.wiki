# Flash and boot AOSP images

```
fastboot erase dtbo
fastboot erase misc

fastboot format:ext4 metadata
fastboot format:ext4 userdata

fastboot flash boot boot.img
fastboot flash super super.img

fastboot reboot
```