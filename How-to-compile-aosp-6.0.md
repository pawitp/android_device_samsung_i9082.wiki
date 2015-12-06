An Ubuntu 14.04 setup is recommended. The following command should be used to install required packages:

```
sudo apt-get update
sudo apt-get install git bison build-essential curl flex gnupg gperf libesd0-dev liblz4-tool libncurses5-dev libxml2 libxml2-utils lzop openjdk-7-jdk openjdk-7-jre pngcrush schedtool squashfs-tools xsltproc zip zlib1g-dev g++-multilib gcc-multilib lib32ncurses5-dev lib32readline-gplv2-dev lib32z1-dev
```

The repo command should also be downloaded and installed:
```
sudo wget https://storage.googleapis.com/git-repo-downloads/repo -O /usr/local/bin/repo
```

Then in the desired directory, initialize the git repositories:
```
repo init -u https://android.googlesource.com/platform/manifest -g all,-notdefault,-device,-mips,-x86,-darwin -b android-6.0.0_r1
```

Within the current folder, create .repo/local_manifests/local.xml with the following contents:
```
<?xml version="1.0" encoding="UTF-8"?>
<manifest>
  <remote name="github" fetch="https://github.com/" />
  <project name="pawitp/android_device_samsung_i9082" path="device/samsung/i9082" remote="github" revision="aosp-6.0"/>
  <project name="pawitp/android_kernel_samsung_i9082" path="kernel/samsung/i9082" remote="github" revision="aosp-6.0"/>
  <project path="external/stlport" name="platform/external/stlport" revision="refs/tags/android-5.1.1_r24" />
  <remove-project name="platform/external/chromium-webview"/>
  <project name="pawitp/android_external_chromium-webview" path="external/chromium-webview" remote="github" revision="aosp-6.0"/>
</manifest>
```

Do a repo sync to download all the sources:
```
repo sync
```

Then extract proprietary libraries and apply patches:
```
cd device/samsung/i9082
./extract-files.sh
cd PATCHES
./apply.sh
cd ../../../../
```

Finally, build the ROM:
```
. build/envsetup.sh
lunch aosp_i9082-userdebug
make -j8 otapackage
```
