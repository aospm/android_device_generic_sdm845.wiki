# device/generic/sdm845 (AOSP device config for SDM845 devices)

This device repo aims to support booting AOSP on SDM845 devices supported by the mainline Linux kernel.

## Supported devices

* OnePlus 6 (enchilada)
* [Xiaomi PocoPhone F1 (beryllium)](https://github.com/aospm/android_device_generic_sdm845/wiki/Xiaomi-PocoPhone-F1)

# How to build and flash AOSP images?

* Download source and build AOSP images

```bash
mkdir aosp-repo
cd aosp-repo
repo init -u https://android.googlesource.com/platform/manifest -b master
git clone https://github.com/aospm/android_local_manifests .repo/local_manifests -b main
repo sync -j$nproc
source build/envsetup.sh
# See table above
lunch <codename>-userdebug # Where <codename> is the codename of your device
make -j$nproc
```

  NOTE: To get display working on SDM845, we need supported Adreno
        firmware binaries, otherwise the device will not boot to UI.

        Adreno binaries are shipped with non-distributable license,
        hence I'm not shipping them in my build setup. You can
        extract Adreno a630_* firmware binaries from a working
        device build. I extracted mine from
        lineage-16.0-20190612-nightly-beryllium-signed.zip ;)

        OnePlus 6 firmware can be obtained here: https://gitlab.com/sdm845-mainline/firmware-oneplus-sdm845/-/tree/aosp
        Make sure you clone the aosp branch.

        Copy the contents to `out/target/product/sdm845/vendor/firmware`
        (adjust sdm845 to your lunch target) and run "make -j$nproc" to#
        create vendor.img again.

* Flash and boot AOSP images -->

```
fastboot flash system system.img
fastboot flash vendor vendor.img
fastboot flash userdata userdata.img
fastboot flash boot boot.img
fastboot reboot
```

# How to run custom kernels?

These steps only work for android-mainline kernels which android build files included. You may also want to build your own kernels manually and copy the output.
After building your kernel, do:
```
make <make flags> INSTALL_MOD_PATH=modules modules_install
```
Then see [this gist](https://gist.github.com/calebccff/9444e896d8befeb0f9a772d28480d38d) for an example script to copy kernel build output.

* Run following commands to clone the kernel source and
  prebuilt Android toolchains and build scripts:

```
mkdir kernel-repo
cd kernel-repo
repo init -u https://android.googlesource.com/kernel/manifest -b common-android-mainline
git clone git@github.com:pundiramit/android-local-manifests.git .repo/local_manifests -b kernel
repo sync -j$nproc
BUILD_CONFIG=beryllium/build.config.beryllium ./build/build.sh
```

* Delete all objects in aosp-repo/device/generic/sdm845/prebuilt-kernel/android-mainline/
  then copy build artifacts from kernel-repo/out/beryllium-android-mainline/dist/ to
  aosp-repo/device/generic/sdm845/prebuilt-kernel/android-mainline/ build
  AOSP images again.

```
cd aosp-repo
source build/envsetup.sh
lunch beryllium-userdebug
make TARGET_KERNEL_USE=mainline -j$nproc
```

* Now reflash the images as above and boot with your custom kernel.

  NOTE:

        By default the above instructions will sync/download
        beryllium-android-mainline branch to kernel-repo/beryllium directory.
        If you want to reproduce android12-5.4 or GKI build then checkout
        common-android12-5.4 repo manifest and beryllium-android-5.4 branch instead.

## Debugging boot failures

If the latest AOSP manifests don't boot for you, I (try to) maintain a known-booting manifest for AOSP builds with fixed SHA's for each project, try the following:

```sh
# First save the current broken manifest for later debugging
repo manifest -r -o upstream-broken-manifest.xml
# Check out the known-booting manifest
pushd .repo/manifests
git remote add aospm https://github.com/aospm/platform_manifest.git
git fetch aospm
git checkout aospm/aospm/booting
popd
repo init -m aospm-booting.xml
repo sync -j4
```

Then try and build again, if that fixes your build you can start to narrow down the problem by generating a diff between the booting manifest and the upstream one

```sh
diff .repo/manifests/aospm-booting.xml upstream-broken-manifest.xml
```


# ToDo -->
* LEDs and Brightness Control
* Camera
* Modem / RIL / Voice Call
* Battery Stats
* Sensors and Accelerometers