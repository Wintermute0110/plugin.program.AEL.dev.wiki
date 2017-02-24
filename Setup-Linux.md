Emulator application and argument setup for Linux using Retroarch and MAME.
Detailed MAME configuration here. Detailed Retroarch configuration here.
A detailed list of supported Retroarch cores is on the [Libretro wiki](http://wiki.libretro.com/index.php?title=Main_Page).
Also the [Libretro super information files](https://github.com/libretro/libretro-super/tree/master/dist/info) on Github.

<a name="systems"></a>
***
### Supported systems ###

| Category         | System/Platform |
| :------:         | :-------------: |
| <sub>Atari</sub> | <sub>[Atari 2600](#about)</sub> |

<a name="a2600"></a>
***
### Atari 2600 ###

#### Libretro Stella core

* Support loading `zip` files.
* No BIOS required.
* Extensions supported: `a26, bin`.
* [Stella core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/stella_libretro.info)

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>root_category</category>
  <name>Sega Master System (MAME)</name>
  <application>E:\Mame 0179\mame64.exe</application>
  <args>smspal -cart &quot;%rom%&quot;</args>
  <args_extra>sms -cart &quot;%rom%&quot;</args_extra>
  <args_extra>smsjap -cart &quot;%rom%&quot;</args_extra>
  <romext>zip</romext>
  <rompath>E:\AEL-roms\sms-roms\</rompath>
  <path_assets>E:\AEL-assets\sms-assets</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```

<a name="a5200"></a>
***
### Atari 5200 ###

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>root_category</category>
  <name>Sega Master System (MAME)</name>
  <application>E:\Mame 0179\mame64.exe</application>
  <args>smspal -cart &quot;%rom%&quot;</args>
  <args_extra>sms -cart &quot;%rom%&quot;</args_extra>
  <args_extra>smsjap -cart &quot;%rom%&quot;</args_extra>
  <romext>zip</romext>
  <rompath>E:\AEL-roms\sms-roms\</rompath>
  <path_assets>E:\AEL-assets\sms-assets</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```
