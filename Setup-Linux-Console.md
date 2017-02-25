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

#### Retroarch

* Stella core supports loading `zip` files. Extensions supported: `a26, bin`.
* Stella core requires no BIOS.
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

To be completed.

<a name="atari-5200"></a>
***
### Atari 5200 ###

#### Retroarch

* Atari800 core supports loading `zip` files.
* [Atari800 core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/atari800_libretro.info)

BIOS name  | MD5                              | Notes                                |
-----------|----------------------------------|--------------------------------------|
`5200.rom` | 281f20ea4320404ec820fb7ec0693b38 | Mandatory. Found on MAME `a5200.zip` |

```
To be completed
```

<a name="atari-7800"></a>
***
### Atari 7800 ###

#### Retroarch

* ProSystem core ZIP files?
* [ProSystem core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/prosystem_libretro.info)

BIOS name           | MD5                              | Notes                                            |
--------------------|----------------------------------|--------------------------------------------------|
`7800 BIOS (U).rom` | 0763f1ffb006ddbe32e52d497ee848ae | Optional. Found on MAME `a7800.zip` as `7800.u7` |

```
To be completed
```

<a name="atari-jaguar"></a>
***
### Atari Jaguar ###

#### Retroarch

* Virtual Jaguar core ZIP files?
* Virtual Jaguar requires no BIOS.
* [Virtual Jaguar core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/virtualjaguar_libretro.info)

```
To be completed
```

<a name="atari-lynx"></a>
***
### Atari Lynx ###

#### Retroarch

* Beetle Lynx core ZIP files?
* Beetle Lynx core requires BIOS `lynxboot.img`. For Handy core the BIOS is optional.
* [Beetle Lynx core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_lynx_libretro.info)
* [Handy core INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/handy_libretro.info)

BIOS name      | MD5                              | Notes                                              |
---------------|----------------------------------|----------------------------------------------------|
`lynxboot.img` | fcd403db69f54290b51035d82f835e7b | Mandatory. Found on MAME `lynx.zip` as `lynxa.bin` |

```
To be completed
```

