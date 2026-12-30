**Tools:** ADB, Autopsy, file.

Check ADB:

```
adb devices
```

Check Android device information:

```
adb shell getprop ro.build.version.release
```

List accessible storage:

```
adb shell ls -la /sdcard/
```

Inspect supplied Android image:

```
file android_sdcard.img
```

Check partitions:

```
fdisk -l android_sdcard.img
```

Calculate file hash:

```
sha256sum android_sdcard.img
```

You may also use Autopsy to inspect an authorized forensic image.