# Install Android Studio
Install Android Studio at https://developer.android.com/sdk/index.html.

Run Android Studio.
```
$ android-studio/bin/studio.sh
```
You should also install the Android Wear SDK and some packages using the Android SDK Manager:

* Android 5.1 (API 22)
* Android SDK Tools 24 or later
* Android Wear ARM Intel x86 Atom System Image for Android 5.1.1 (API 22)
* Android Wear ARM EABI v7a System Image for Android 5.1.1 (API 22)

# Running Android Wear Emulator
* Install KVM using the below command.
```
sudo apt-get install qemu-kvm libvirt-bin ubuntu-vm-builder bridge-utils
```
* Run AVD Manager from Tools-Android-AVD Manager.

Create a virtual device as follows:

* Category : Wear
* Name: Android Wear Round
* Size: 1.65’’
* Resolution: 320x320

You should Check “Use Host GPU”

If you get the error message (couldn't get path to resize2fs binary), install system-config-lvm.
```
sudo apt-get install system-config-lvm
```

Verify devices or emulator connected your computer using the following command:
```
adb devices -l
```
# Connect your Android Wear Watch
For your information, I tested this instruction with [LG Watch Urbane(LG-W150)](http://www.amazon.com/LG-Watch-Urbane-Wearable-Smart/dp/B00W3E5FYW) in Ubuntu 14.04.

When checking your Android watch on your host system, you may see the following message:
```
$ adb devices
* daemon not running. starting it now on port 5037 *
* daemon started successfully *
List of devices attached 
????????????	no permissions
```
Here is the instructions how to fix this problem:
* Create this file: /etc/udev/rules.d/51-android.rules.
* Add the USB vendor to the file (for LG Watch Urbane)
```
SUBSYSTEM=="usb", ATTR{idVendor}=="18d1", MODE="0666", GROUP="plugdev"
```
```
$ chmod a+r /etc/udev/rules.d/51-android.rules
```

You need to change idVendor if you have different watch:
http://developer.android.com/tools/device.html

```
$ sudo /etc/init.d/udev restart
$ sudo adb kill-server
$ adb devices

List of devices attached 
505KPZK0090000	device
```

# Build Crosswalk for Android
## Check out source code
```
$ git clone git@github.com:joone/chromium-crosswalk.git
$ git checkout 2016.04.css-round-display-edtior-draft-1
```
```
$ git clone git@github.com:joone/crosswalk.git
$ git checkout 2016.02.device-radius
``` 
## Update source code and tools
You had better update source code manually:

1. Edit git/crosswalk/.gclient
2. Set "Managed" to False

Then, you can manually update the source code by run git pull, but chromium-crosswalk repository is not fast-forward, so you need to reset the head with the commit that can be fast-forward.

```
$ cd git/crosswalk
$ gclient runhooks  <= it allows to download android_tools
```
## Build instructions:
```
$ cd git/crosswalk/src
$ export XWALK_OS_ANDROID=1
$ sudo ./build/install-build-deps-android.sh
$ cd git/crosswalk
$ echo "{ 'GYP_DEFINES': 'OS=android target_arch=ia32', }" > chromium.gyp_env
or echo "{ 'GYP_DEFINES': 'OS=android target_arch=arm', }" > chromium.gyp_env
$ cd git/crosswalk/src
$ xwalk/build/android/envsetup.sh
$ export GYP_GENERATORS='ninja'
$ unset GYP_DEFINES (if you already have GYP_DEFINES environment variable)
You may need to run gclient sync to install android_tools as a third_parties if there is not android_tools under the third_parties.
$ python xwalk/gyp_xwalk
$ ninja -C out/Release xwalk_core_shell_apk xwalk_runtime_client_shell_apk
$ ninja -C out/Release xwalk_runtime_lib_apk xwalk_builder
```
## Install apk files and run applications
![](https://raw.githubusercontent.com/joone/wiki/master/res/watch_crosswalk.png)

If you install the apk files well, you may find the applications on Android wear launcher:

### Hello World demo 
![](https://raw.githubusercontent.com/joone/wiki/master/res/watch_hello.png)

Source code location:
/src/xwalk/app/android/app_hello_world/src/org/xwalk/app/hello/world/HelloWorldActivity.java

```
$ ninja -C out/Release xwalk_app_hello_world_apk
$ adb -s emulator-5554 install -r out/Release/apks/XWalkRuntimeLib.apk
$ adb -s emulator-5554 install -r out/Release/apks/XWalkAppHelloWorld.apk
$ adb -s emulator-5554 shell am start -n org.xwalk.app.hello.world/org.xwalk.app.hello.world.HelloWorldActivity
```
### XWalk Runtime Client Shell
![](https://raw.githubusercontent.com/joone/wiki/master/res/watch_launcher.png)

Source code location:
xwalk/app/android/runtime_client_shell/src/org/xwalk/runtime/client/shell/XWalkRuntimeClientShellActivity.java

This is Crosswalk launcher that allows you to open html files on local file system.
```
$ adb -s emulator-5554 install -r out/Release/apks/XWalkRuntimeLib.apk
$ adb -s emulator-5554 install -r out/Release/apks/XWalkRuntimeClientShell.apk
$ adb shell am start -n org.xwalk.runtime.client.shell/org.xwalk.runtime.client.shell.XWalkRuntimeClientShellActivity
```
Follow the Android build instructions at [here](https://crosswalk-project.org/contribute/building_crosswalk.html) for more details.

# Tips
## Check logs
```
$ adb logcat
```
### Upload files
```
$ adb push anand.jpg /data/local
```

## Adb
```
$ adb shell pm list packages
$ adb uninstall org.chromium.chrome
$ adb install -r ChromePublic.apk
```
# Troubleshooting
## Unable to run mksdcard SDK tool
http://stackoverflow.com/questions/28847151/unable-to-install-android-studio-in-ubuntu