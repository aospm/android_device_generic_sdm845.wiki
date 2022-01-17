You need to choose between `android-mainline` or `GKI` below.

## android-mainline

These steps only work for android-mainline kernels which android build files included. You may also want to build your own kernels manually and copy the output.
After building your kernel, do:
```
make <make flags> INSTALL_MOD_PATH=modules modules_install
```
Then see [this gist](https://gist.github.com/calebccff/9444e896d8befeb0f9a772d28480d38d) for an example script to copy kernel build output.

## GKI

Run following commands to clone the kernel source and prebuilt Android toolchains and build scripts:

```
mkdir kernel-repo
cd kernel-repo
repo init -u https://android.googlesource.com/kernel/manifest -b common-android-mainline
git clone git@github.com:pundiramit/android-local-manifests.git .repo/local_manifests -b kernel
repo sync -j$nproc
BUILD_CONFIG=beryllium/build.config.beryllium ./build/build.sh
```

Delete all objects in `aosp-repo/device/generic/sdm845/prebuilt-kernel/android-mainline/`.<br>
Then copy build artifacts from `kernel-repo/out/beryllium-android-mainline/dist/` to
`aosp-repo/device/generic/sdm845/prebuilt-kernel/android-mainline/` and build AOSP images again.

```
cd aosp-repo
source build/envsetup.sh
lunch beryllium-userdebug
make TARGET_KERNEL_USE=mainline -j$nproc
```

Now reflash the images as above and boot with your custom kernel.

> NOTE:
>
> By default the above instructions will sync/download
> `beryllium-android-mainline` branch to `kernel-repo/beryllium` directory.<br>
> If you want to reproduce `android12-5.4` or GKI build then checkout
> `common-android12-5.4` repo manifest and `beryllium-android-5.4` branch instead.