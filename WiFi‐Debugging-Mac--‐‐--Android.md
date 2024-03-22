1. Install [Android SDK Platform Tools](https://developer.android.com/tools/releases/platform-tools)
2. Pair device via adb
   - Enable Developer Mode on Android Device
   - Enable WiFi Debugging and select "Pair Device using pairing code"
   - Pair Mac to Android Device: `./adb pair IP:PORT`
      - Enter pairing code
3. Connect with device
   - `./adb connect IP:PORT`
   - ⚠️ Other port (debugging port)
4. Use device in Android Studio :smile:
5. `./adb disconnect`

_Optional:_

Add ADB to bash profile.
```
export PATH=$PATH:/path/to/extracted/folder/
```