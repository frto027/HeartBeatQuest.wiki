## Game Version Support Matrix

If you have trouble with the latest mod version with an old game version, the best solution is upgrade your game version! Please open [issue](https://github.com/frto027/HeartBeatQuest/issues) if you find any bug about the mod.  
You can also download the developer tested mod of your game version.

> Again, please please please upgrade your game version if possible. Old games are often abandoned by mod developers.

The latest not tested version can be found at the [github action](https://github.com/frto027/HeartBeatLanClientBSQuest/actions/workflows/qmod_build.yml) page, or [pull request](https://github.com/frto027/HeartBeatLanClientBSQuest/pulls) page for the latest game version by an auto bump robot if avaliable.

<table>
<tr><th>Mod Version</th><th>Compat Game Ver</th><th> Developer Tested Game Ver</th><th> Comment </th></tr>
<tr>
  <td><code>0.4.1</code></td>
  <td rowspan=4> <code>1.35.0</code> <code>1.37.0</code> <code>1.40.4</code> <code>1.40.6</code> <code>1.40.7</code> <code>1.40.8</code> </td>
  <td> <code>1.37.0</code> <code>1.40.8</code></td>
  <td>This is a pre-release.</td>
</tr>
<tr>
  <td><code>0.4.0</code></td>
  <td> <code>1.40.8</code></td>
  <td>This is a pre-release.</td>
</tr>
<tr>
  <td><code>0.3.7</code></td>
  <!-- td -->
  <td><code>1.37.0</code> <code>1.40.8</code></td>
  <td></td>
</tr>
<tr><td><code>0.3.4</code> - <code>0.3.6</code></td><td><code>1.40.8</code></td><td></td></tr>
<tr><td><code>0.3.3</code></td><td> <code>1.35.0</code> <code>1.37.0</code> <code>1.40.6</code> <code>1.40.7</code> <code>1.40.8</code></td><td></td></tr>
<tr><td><code>0.3.2</code></td><td> <code>1.40.6</code> </td><td> <code>1.40.6</code></td><td></td></tr>
<tr><td><code>0.3.0</code></td><td> <code>1.40.4</code></td><td><code>1.40.4</code></td><td></td></tr>
<tr><td><code>0.2.3</code> - <code>0.2.6</code></td><td> <code>1.37.0</code> </td><td> <code>1.37.0</code></td><td></td></tr>
<tr><td><code>0.2.0</code> - <code>0.2.2</code></td><td> <code>1.35.0</code></td><td><code>1.35.0</code></td><td></td></tr>
<tr><td><code>0.1.0</code> - <code>0.1.1</code></td><td> <code>1.28.0</code></td><td><code>1.28.0</code></td><td> Very early version, hard to use, don't use it</td></tr>
</table>

## Key Features

Feature | Supported Version
--|--
Compat with more BLE Device | `0.4.0` or higher version
Replay support | `0.3.5` or higher version, with replay mod v0.5.0(for game 1.40.8)
Pulsoid data source | `0.3.4` or higher version
HypeRate data source | `0.2.6` or higher version
Beatleader record | `0.2.5` or higher version, with beatleader 0.8.63(for game 1.37.0) or higher version
OSC data source | `0.2.2` or higher version
Bluetooth inside the game|`0.2.1`

# Mod ID

This mod uses ID `HeartBeatLanReceiver` for historical reason. 

The data source `LAN`, which mentioned in the old mod ID, is removed in the `v0.3.5`. It is replaced by `OSC` data source.
