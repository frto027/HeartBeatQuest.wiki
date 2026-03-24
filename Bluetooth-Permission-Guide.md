> [!TIP]
> You don't need follow this guide if you are in the normal release. Just turn on Bluetooth permission toggle in your mbf's settings and repatch your game.

# Bluetooth Permission Guide

For mod version `>=0.4.0`, the BLE connection progress has been changed. There are multiple setup options for you.

For mod version `<0.4.0`, You can just refert to [this section](#bluetooth-permission-for-mod-version-040).

## All in one setup

This should works for all game versions and all mod version (including mod version `<0.4.0` or `>=0.4.0`).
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

## Detail setup

The following guide is only for mod version `>=0.4.0`.

For BeatSaber, you have two options to setup your manifest. The mod will automatically detect which setup you've done with the game's permission list.

### Setup1: Enable Bluetooth without LOCATION permission

> [!TIP]
> This setup need you add a flag to permission. If you have trouble, please use the setup2.

You need:
>        android.permission.BLUETOOTH_SCAN , and with flag neverForLocation 
>        android.permission.BLUETOOTH_CONNECT

The manifest patch should looks like this (if your patch tools are generate manifest binary with tools like [aapt2](https://developer.android.com/tools/aapt2)):
```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

If you're using mbf, you need add this to your manifest's xml manually. Do **NOT** use the previous one and your game will be uninstalled. Use this instead:

```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="65536" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

### Setup2: Bluetooth with LOCATION permission

You need:
>        android.permission.BLUETOOTH_SCAN 
>        android.permission.BLUETOOTH_CONNECT
>        android.permission.ACCESS_FINE_LOCATION

And you MUST enable **accuracy** location for your Quest's system, follow [the meta's guide](https://www.meta.com/help/quest/1202271140482151). Read more about the mod's behavior [here](https://github.com/frto027/HeartBeatQuest/wiki/Enable-Location-Permission-for-your-Quest's-system).
<!--
### For game sdk version `<= 30`

You don't need this setup. Because Beatsaber 1.37.0 already have sdk version 32.

You need:
>        android.permission.BLUETOOTH
>        android.permission.BLUETOOTH_ADMIN
>        android.permission.ACCESS_FINE_LOCATION

And you MUST enable **accuracy location** for your Quest's system, follow [the meta's guide](https://www.meta.com/help/quest/1202271140482151). Read more about the mod's behavior [here](https://github.com/frto027/HeartBeatQuest/wiki/Enable-Location-Permission-for-your-Quest's-system).

-->

## Bluetooth permission for mod version `<0.4.0`

You need patch the game with the following permission if you are using the mod with version `<0.4.0`:

>        android.permission.BLUETOOTH
>        android.permission.BLUETOOTH_CONNECT
