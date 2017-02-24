Emulator application and argument setup for Linux using Retroarch and MAME.
Detailed MAME configuration here. Detailed Retroarch configuration here.
A detailed list of supported Retroarch cores is on the [Libretro wiki](http://wiki.libretro.com/index.php?title=Main_Page).
Also the [Libretro super information files](https://github.com/libretro/libretro-super/tree/master/dist/info) on Github.

<a name="systems"></a>
***
### Supported systems ###

| Category            | System/Platform | Release date  |  DAT support  |
| :------:            | :-------------: | :-----------: | :-----------: |
| <sub>Atari</sub>    | <sub>[Atari 2600](#atari-2600)</sub>         | 1977 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari 5200](#atari-5200)</sub>         | 1982 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari 7800](#atari-7800)</sub>         | 1986 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari Lynx](#atari-lynx)</sub>         | 1989 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari Jaguar](#atari-jaguar)</sub>     | 1993 | NoIntro |
| <sub>Nintendo</sub> | <sub>[Game Boy](#nintendo-gb)</sub>          | 1989 | NoIntro |
| <sub>Nintendo</sub> | <sub>[Game Boy Color](#nintendo-gbc)</sub>   | 1998 | NoIntro |
| <sub>Nintendo</sub> | <sub>[Game Boy Advance](#nintendo-gbc)</sub> | 2001 | NoIntro |

<a name="atari-2600"></a>
***
### Atari 2600 ###

#### Retroarch Stella core

* Supports loading `zip` files. Extensions supported: `a26, bin`.
* No BIOS required.
* [Stella core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/stella_libretro.info)

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>Atari</category>
  <name>Atari 2600 (Retroarch)</name>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/stella_libretro.so -f &quot;%rom%&quot;</args>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-roms/atari-2600/</rompath>
  <path_assets>/home/kodi/AEL-assets/atari-2600/</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```

#### MAME

```
To be completed
```

<a name="atari-5200"></a>
***
### Atari 5200 ###

```
To be completed
```

<a name="nintendo-gb"></a>
***
### Game Boy ###

#### Retroarch xxxx core

```
To be completed
```

#### MAME

```
To be completed
```
