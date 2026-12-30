
```
# ADB — Android Debug Bridge
adb devices
adb shell
adb pull /data/data/com.app.package/databases/app.db
adb push payload.apk /sdcard/
adb install app.apk
adb logcat

# APK analysis (static)
apktool d app.apk                     # decompile
unzip -o app.apk -d extracted/        # extract raw contents
cat extracted/AndroidManifest.xml     # check permissions

# Looking for hardcoded secrets
grep -r "api_key\|password\|secret" extracted/
```