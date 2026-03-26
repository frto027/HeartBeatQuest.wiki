> [!TIP]
> **Using the normal release?** You don't need this guide. Enable the Bluetooth permission toggle in your mbf settings and repatch your game.

# Bluetooth Permission Guide

**Jump to your situation:**
- [All-in-one setup](#all-in-one-setup) — works for every version, simplest option
- [Minimum permission setup](#minimum-permission-setup) — Minimum setup for mod `>=0.4.0`. pick one of Setup 1 or Setup 2
- [Mod version `<0.4.0` (legacy)](#mod-version-040-legacy) — Using mod `<0.4.0`? jump straight here

---

## All-in-one setup

The safest choice. Works for **all game versions** and **all mod versions**.

```
android.permission.BLUETOOTH
android.permission.BLUETOOTH_SCAN
android.permission.BLUETOOTH_CONNECT
android.permission.ACCESS_FINE_LOCATION
```

> [!WARNING]
> You must enable **accuracy location** on your Quest system. Follow [Meta's guide](https://www.meta.com/help/quest/1202271140482151).

If you'd rather avoid the location permission entirely, see [Setup 2](#setup-2--bluetooth-without-location-permission) below.

---

## Minimum permission setup

> [!NOTE]
> This section is for mod version `>=0.4.0` only. The mod auto-detects your setup from the game's permission list.

Choose **one** of the following setups.

---

### Setup 1 — Bluetooth with location permission ✓ Recommended

```
android.permission.BLUETOOTH_SCAN
android.permission.BLUETOOTH_CONNECT
android.permission.ACCESS_FINE_LOCATION
```

> [!WARNING]
> You must enable **accuracy location** on your Quest system. Follow [Meta's guide](https://www.meta.com/help/quest/1202271140482151).

---

### Setup 2 — Bluetooth without location permission

> [!TIP]
> This setup requires adding a special flag to one permission. If anything goes wrong, fall back to [Setup 1](#setup-1--bluetooth-with-location-permission--recommended).

```
android.permission.BLUETOOTH_SCAN   ← requires the neverForLocation flag
android.permission.BLUETOOTH_CONNECT
```

**If you're using a standard manifest tool (e.g. [aapt2](https://developer.android.com/tools/aapt2)):**

```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="neverForLocation" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

**If you're using mbf:**

> [!CAUTION]
> Do **NOT** use `neverForLocation` as a string in mbf — it will cause the game to be uninstalled. Use the numeric equivalent `65536` instead:

```xml
<uses-permission android:name="android.permission.BLUETOOTH_SCAN"
    android:usesPermissionFlags="65536" />
<uses-permission android:name="android.permission.BLUETOOTH_CONNECT" />
```

> `65536` is the numeric value of `neverForLocation` required by mbf's manifest format.

---

### Setup 3 — SDK version `<= 30` (documentation only)

> [!CAUTION]
> **Do not follow this setup.** It is included for reference only. BeatSaber 1.35.0 — the oldest version this mod supports — already targets SDK 32, so this path is never needed.

<details>
<summary>Show anyway</summary>

The mod has code that works for games that SDK version `<= 30`.

```
android.permission.BLUETOOTH
android.permission.BLUETOOTH_ADMIN
android.permission.ACCESS_FINE_LOCATION
```

</details>

---

## Mod version `<0.4.0` (legacy)

Patch the game with only these two permissions:

```
android.permission.BLUETOOTH
android.permission.BLUETOOTH_CONNECT
```
