The mod records hearts data to replay file with mod ID `HeartBeatQuest`. For historical reasons, `HRCounter` also uses this mod ID.

little endian, 4 byte int, 4 byte float, string(length+bytes), which follows [BSOR](https://github.com/BeatLeader/BS-Open-Replay) format

```
version                 - int, the value is always 1
dataCount               - int, how many {time, heartRate} data we will have later

{                       - heart rate datas, repeat dataCount times
  time                  - float, timestamp
  heartRate             - int, heart rate data
}

heartRateDeviceName     - string(4b-length int, follows length-bytes content), a utf-8 format byte array

- The remaining data may not exist in the replay file, check the replay custom data length before read them.

hrAgent                 - string, just like 'user agent' in webbrowser, describe what the heart rate mod is. e.g. the mod name and mod version

- For future compatability, you should assume that there may be more data in the replay file.

```

If you have any idea about the record data, please concat me with issue or discord (@frto027).

# Field Describe

## `version`

the version number will not bump unless any existing field is changed/removed from the define.

If this number is not 1, you should not read the remains data. Your reader need update.

## `time`

the HeartBeatQuest mod read timestamp from 'audioTimeSyncController->songTime', in seconds.

## `heartRateDeviceName`

For the HeartBeatQuest mod:
- the Bluetooth device will record this as their own device name. In [Modified UTF-8](https://en.wikipedia.org/wiki/UTF-8#Modified_UTF-8) encoding that directly from `JavaVM`.
- other data sources has no device name is recorded as `<osc>`, `<hyperate>`,`<pulsoid>`,`<lan>`
- if user disable the device name upload in mod config, the name will be `<hidden>`
- if the mod can't know the device name, it will be `<unknown>`. This usually doesn't happen.

## `hrAgent`

> [!Important]
> **Always add this when you recording**  
> If you are developing a mod that reuse the `HeartBeatQuest` custom data ID and the structure for convenience, you MUST add a `hrAgent` to tell the reader that you are not the early version of `HeartBeatQuest` mod. This value also tells the reader how to fix the data if your recorder has any bug or unique behavior, so please avoid using fake hrAgent.


This string in record file help you identify the mod name and version that record the data.

### Mod Behavior: early version of `HeartBeatQuest`

You can assume that heart data without this field comes from earlier versions of `HeartBeatQuest`.

`HeartBeatQuest` mod record `hrAgent` in `v0.3.6` or later version.

# Sample Replay file

- [beatleader 21925389](https://replay.beatleader.com/?scoreId=21925389) Recorded by HeartBeatQuest, without `hrAgent`.
