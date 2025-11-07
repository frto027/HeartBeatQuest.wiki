The mod records hearts data to replay file with mod ID `HeartBeatQuest`. For historical reasons, `HRCounter` also uses this mod ID.

little endian, 4 byte int, 4 byte float, string(length+bytes), which follows [BSOR](https://github.com/BeatLeader/BS-Open-Replay) format

```
version                 - int, the value is always 1
dataCount               - int, how many {time, heartRate} data we will have later

{                       - heart rate datas, repeat dataCount times
  time                  - float, timestamp, the mod read it from 'audioTimeSyncController->songTime'
  heartRate             - int, heart rate data
}

heartRateDeviceName     - string(4b-length int, follows length-bytes content), a utf-8 format byte array directly from from Java VM

- The remaining data may not exist in the replay file, check the replay custom data length before read them.

hrAgent                 - string, just like 'user agent' in webbrowser, describe what the heart rate mod is. e.g. the mod name and mod version

- For future compatability, you should assume that there may be more data in the replay file.

```
# version number

the version number will not bump unless any existing field is changed/removed from the define.

# future compat, for data reader

More field will be appended to the tail of stucture, if needed. You don't need read all data.

# backward compat, for data recorder

Please record data as much as possible if you could provide them.

If you don't want or can't provide one data, leave a default value to tell the data reader.

# heartRateDeviceName

- the Bluetooth device will record this as their own device name.
- other data sources has no device name is recorded as `<osc>`, `<hyperate>`,`<pulsoid>`
- if user disable the device name upload in mod config, the name will be `<hidden>`
- if the mod can't know the device name, it will be `<unknown>`. This usually doesn't happen.

# hrAgent

This string in record file help you identify the mod that record the data.

HeartBeatQuest mod did not record `hrAgent` before `v0.3.6`.

