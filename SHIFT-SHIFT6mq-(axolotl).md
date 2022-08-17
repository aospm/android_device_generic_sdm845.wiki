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