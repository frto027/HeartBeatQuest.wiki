For mod version `>0.3.7`, the BLE connection progress has been changed. There are multiple setups for you depends on your game's apk version.

### All in one setup

This should works for all game versions and all mod version(including mod version `<=0.3.7`).
```
android.permission.BLUETOOTH
android.permission.BLUETOOTH_SCAN
android.permission.BLUETOOTH_CONNECT
android.permission.ACCESS_FINE_LOCATION
```
And you MUST enable ACCURACY LOCATION for your Quest's system, follow [the meta's guide](https://www.meta.com/help/quest/1202271140482151). Read more about the mod's behavior [here](https://github.com/frto027/HeartBeatQuest/wiki/Enable-Location-Permission-for-your-Quest's-system).

However, you don't need FINE LOCATION permission if:
- You are playing a newer game version like `1.40.8` that target sdk `>30`.
- Patch the game's manifest properly

See the following section for minimum permission setup.

### For game sdk version `> 30` without FINE_LOCATION permission setup

You need:
>        android.permission.BLUETOOTH_SCAN , and with flag neverForLocation 
>        android.permission.BLUETOOTH_CONNECT

The manifest patch should looks like this:
```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```
### For game sdk verison `> 30` with FINE_LOCATION permission setup

You need:
>        android.permission.BLUETOOTH_SCAN 
>        android.permission.BLUETOOTH_CONNECT
>        android.permission.ACCESS_FINE_LOCATION

And you MUST enable ACCURACY LOCATION for your Quest's system, follow [the meta's guide](https://www.meta.com/help/quest/1202271140482151). Read more about the mod's behavior [here](https://github.com/frto027/HeartBeatQuest/wiki/Enable-Location-Permission-for-your-Quest's-system).

### For game sdk version `<= 30`

You don't need this setup. Because Beatsaber 1.37.0 already have sdk version 32.

You need:
>        android.permission.BLUETOOTH
>        android.permission.BLUETOOTH_ADMIN
>        android.permission.ACCESS_FINE_LOCATION

And you MUST enable ACCURACY LOCATION for your Quest's system, follow [the meta's guide](https://www.meta.com/help/quest/1202271140482151). Read more about the mod's behavior [here](https://github.com/frto027/HeartBeatQuest/wiki/Enable-Location-Permission-for-your-Quest's-system).

