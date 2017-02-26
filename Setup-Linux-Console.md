Emulator application and argument setup for Linux using Retroarch and MAME.
Detailed MAME configuration here. Detailed Retroarch configuration here.
A detailed list of supported Retroarch cores is on the [Libretro wiki](http://wiki.libretro.com/index.php?title=Main_Page).
Also the [Libretro super information files](https://github.com/libretro/libretro-super/tree/master/dist/info) on Github.

<a name="systems"></a>
***
### Supported systems ###

| Category            | System/Platform | Release date  |  DAT support  |
| :------:            | :-------------: | :-----------: | :-----------: |
| <sub>Atari</sub>    | <sub>[Atari 2600](#atari-2600)</sub>            | 1977 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari 5200](#atari-5200)</sub>            | 1982 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari 7800](#atari-7800)</sub>            | 1986 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari Lynx](#atari-lynx)</sub>            | 1989 | NoIntro |
| <sub>Atari</sub>    | <sub>[Atari Jaguar](#atari-jaguar)</sub>        | 1993 | NoIntro |
| <sub>NEC</sub>      | <sub>[PC Engine](#nec-pcengine)</sub>           | 1987 | NoIntro |
| <sub>NEC</sub>      | <sub>[PC Engine CD-ROM](#nec-pcenginecd)</sub>  | 1988 | n/a |
| <sub>NEC</sub>      | <sub>[SuperGrafx](#nec-sg)</sub>                | 1989 | NoIntro |
| <sub>NEC</sub>      | <sub>[PC-FX](#nec-pcfx)</sub>                   | 1994 | n/a |
| <sub>SNK</sub>      | <sub>[Neo Geo Pocket](#snk-ngp)</sub>           | 1998 | n/a |
| <sub>SNK</sub>      | <sub>[Neo Geo Pocket Color](#snk-ngpc)</sub>    | 1999 | n/a |
| <sub>SONY</sub>     | <sub>[SONY Playstation](#sony-psx)</sub>        | 1994 | NoIntro |
| <sub>SONY</sub>     | <sub>[SONY PSP](#sony-psp)</sub>                | 2004 | NoIntro |

<a name="atari-2600"></a>
***
### Atari 2600 ###

#### Retroarch

* Stella core supports loading `zip` files. ROM extensions: `a26`, `bin`
* Stella core requires no BIOS.
* Stella core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/stella_libretro.info)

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
* Atari800 core requires BIOS `5200.rom` (MD5 `281f20ea4320404ec820fb7ec0693b38`).
  This BIOS can be found on MAME machine `a5200.zip`.
* Atari800 core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/atari800_libretro.info)

```
To be completed
```


<a name="atari-7800"></a>
***
### Atari 7800 ###

#### Retroarch

* ProSystem core ZIP files?
* ProSystem core optionally requires BIOS `7800 BIOS (U).rom` (MD5 `0763f1ffb006ddbe32e52d497ee848ae`).
  This BIOS can be found on MAME machine `a7800.zip` as `7800.u7`.
* ProSystem core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/prosystem_libretro.info)

```
To be completed
```


<a name="atari-jaguar"></a>
***
### Atari Jaguar ###

#### Retroarch

* Virtual Jaguar core ZIP files?
* Virtual Jaguar core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/virtualjaguar_libretro.info)

```
To be completed
```


<a name="atari-lynx"></a>
***
### Atari Lynx ###

#### Retroarch

* Beetle Lynx core ZIP files?
* Beetle Lynx core requires BIOS `lynxboot.img` (MD5  fcd403db69f54290b51035d82f835e7b).
  This BIOS can be found on MAME machine `lynx.zip` as `lynxa.bin`.
* The BIOS is optional in Handy core.
* Beetle Lynx core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_lynx_libretro.info)
* Handy core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/handy_libretro.info)

```
To be completed
```


<a name="nec-pcengine"></a>
***
### NEC PC Engine ###

#### Retroarch

* Beetle PCE Fast core supports loading ZIP files.
  ROM extensions: `pce`, `cue`, `ccd`, `iso`, `img`, `bin`
* Beetle PCE Fast core requires BIOS `syscard3.pce` (MD5 `ff1a674273fe3540ccef576376407d1d`).
* Beetle PCE Fast core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_pce_fast_libretro.info)

```
To be completed
```


<a name="nec-pcenginecd"></a>
***
### NEC PC Engine CD-ROM ###

#### Retroarch

* Beetle PCE Fast core supports loading ZIP files.
  ROM extensions: `pce`, `cue`, `ccd`, `iso`, `img`, `bin`
* Beetle PCE Fast core requires BIOS `syscard3.pce` (MD5 `ff1a674273fe3540ccef576376407d1d`).
* Beetle PCE Fast core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_pce_fast_libretro.info)

```
To be completed
```


<a name="nec-sg"></a>
***
### NEC SuperGrafx ###

#### Retroarch

* Beetle SGX core supports loading ZIP files.
  ROM extensions: `pce`, `sgx`, `cue`, `ccd`
* Beetle SGX core requires BIOS `syscard3.pce` (MD5 `ff1a674273fe3540ccef576376407d1d`).
* Beetle SGX core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_supergrafx_libretro.info)

<a name="nec-pcfx"></a>
***
### NEC PC-FX ###

#### Retroarch

* Beetle PC-FX core ROM extensions: `cue`, `ccd`, `toc`
* Beetle PC-FX core requires BIOS `pcfx.rom` (MD5 `08e36edbea28a017f79f8d4f7ff9b6d7`).
* Beetle PC-FX core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_pcfx_libretro.info)

```
To be completed
```


<a name="snk-ngp"></a>
***
### Neo Geo Pocket ###

#### Retroarch

* Beetle NeoPop core ROM extensions: `ngp`, `ngc`
* Beetle NeoPop core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_ngp_libretro.info)

```
To be completed
```


<a name="snk-ngpc"></a>
***
### Neo Geo Pocket Color ###

#### Retroarch

* Beetle NeoPop core ROM extensions: `ngp`, `ngc`
* Beetle NeoPop core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_ngp_libretro.info)

```
To be completed
```


<a name="sony-psx"></a>
***
### SONY Playstation ###

#### Retroarch

* Beetle PSX core ROM extensions: `cue`, `toc`, `m3u`, `ccd`, `exe`, `pbp`
* Beetle PSX core requires BIOS `scph5500.bin` (MD5 `8dd7d5296a650fac7319bce665a6a53c`), 
  BIOS `scph5501.bin` (MD5 `490f666e1afb15b7362b406ed1cea246`) and
  BIOS `scph5502.bin` (MD5 `32736f17079d0b2b7024407c39bd3050`).
* Beetle PSX core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_psx_libretro.info)

```
To be completed
```


<a name="sony-psp"></a>
***
### SONY PSP ###

#### Retroarch

* PPSSPP core ROM extensions: `elf`, `iso`, `cso`, `prx`, `pbp`
* PPSSPP core requires PPSSPP requires the asset files, lang folder, and flash0 folder inside 
  the `system\PPSSPP` directory.
* PPSSPP core [INFO file](https://github.com/libretro/libretro-super/blob/master/dist/info/ppsspp_libretro.info)

```
To be completed
```
