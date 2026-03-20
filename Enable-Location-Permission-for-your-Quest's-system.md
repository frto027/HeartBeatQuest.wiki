    Some permission setup requires Fine Location permission. You need this permission to allow the mod scan BLE devices. When:
    - You are patching a game's apk that target platform is lower than Android12
    - Or you are patching a game's apk that target platform is at lease Android12, but the `BLUETOOTH_SCAN` permission has no `neverForLocation` flag.

You need enable ACCURACY LOCATION(`ACCESS_FINE_LOCATION`) permission for your quest's system. FOLLOW the meta's [guide](https://www.meta.com/help/quest/1202271140482151) after you patch the game. You need grant **ACCURACY LOCATION** instead of Category Location(coarse location).

The location is not required if you only connect to paired bluetooth devices. But since some devices don't support pair, you MUST patch this permission to connect these devices.
