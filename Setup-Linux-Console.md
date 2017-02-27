Emulator application and argument setup for Linux using Retroarch and MAME.
Detailed MAME configuration here. Detailed Retroarch configuration here.
A detailed list of supported Retroarch cores is on the [Libretro wiki](http://wiki.libretro.com/index.php?title=Main_Page).
Also the [Libretro super information files](https://github.com/libretro/libretro-super/tree/master/dist/info) on Github.

<a name="systems"></a>
***
### Supported systems ###

| Category            | System/Platform | Release date  |  DAT support  |
| :------:            | :-------------: | :-----------: | :-----------: |
| <sub>Atari</sub>    | <sub>[Atari 2600](#atari-2600)</sub>                  | <sub>1977</sub> | <sub>No-Intro</sub> |
| <sub>Atari</sub>    | <sub>[Atari 5200](#atari-5200)</sub>                  | <sub>1982</sub> | <sub>No-Intro</sub> |
| <sub>Atari</sub>    | <sub>[Atari 7800](#atari-7800)</sub>                  | <sub>1986</sub> | <sub>No-Intro</sub> |
| <sub>Atari</sub>    | <sub>[Atari Lynx](#atari-lynx)</sub>                  | <sub>1989</sub> | <sub>No-Intro</sub> |
| <sub>Atari</sub>    | <sub>[Atari Jaguar](#atari-jaguar)</sub>              | <sub>1993</sub> | <sub>No-Intro</sub> |
| <sub>Consoles</sub> | <sub>[Magnavox Odyssey2](#con-odyssey2)</sub>         | <sub>1978</sub> | <sub>No-Intro</sub> |
| <sub>Consoles</sub> | <sub>[Colecovision](#con-coleco)</sub>                | <sub>1982</sub> | <sub>No-Intro</sub> |
| <sub>Consoles</sub> | <sub>[Philips Videopac+](#con-videopac)</sub>         | <sub>1983</sub> | <sub>No-Intro</sub> |
| <sub>Consoles</sub> | <sub>[3DO](#con-3do)</sub>                            | <sub>1993</sub> | <sub>n/a</sub> |
| <sub>Consoles</sub> | <sub>[Bandai WonderSwan](#con-wswan)</sub>            | <sub>1999</sub> | <sub>No-Intro</sub> |
| <sub>Consoles</sub> | <sub>[Bandai WonderSwan Color](#con-wswancolor)</sub> | <sub>2000</sub> | <sub>No-Intro</sub> |
| <sub>NEC</sub>      | <sub>[PC Engine](#nec-pcengine)</sub>           | <sub>1987</sub> | <sub>No-Intro</sub> |
| <sub>NEC</sub>      | <sub>[PC Engine CD-ROM2](#nec-pcenginecd)</sub> | <sub>1988</sub> | <sub>n/a</sub> |
| <sub>NEC</sub>      | <sub>[SuperGrafx](#nec-sg)</sub>                | <sub>1989</sub> | <sub>No-Intro</sub> |
| <sub>NEC</sub>      | <sub>[PC-FX](#nec-pcfx)</sub>                   | <sub>1994</sub> | <sub>n/a</sub> |
| <sub>Nintendo</sub> | <sub>[Game Boy](#nintendo-gb)</sub>             | <sub>1989</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[Game Boy Color](#nintendo-gbcolor)</sub>  | <sub>1998</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[Game Boy Advance](#nintendo-gba)</sub>    | <sub>2001</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[Pokemon Mini](#nintendo-pokemini)</sub>   | <sub>2001</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[DS](#nintendo-ds)</sub>                   | <sub>2004</sub> | <sub>n/a</sub> |
| <sub>Nintendo</sub> | <sub>[NES](#nintendo-nes)</sub>                 | <sub>1983</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[FDS](#nintendo-fds)</sub>                 | <sub>1986</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[SNES](#nintendo-snes)</sub>               | <sub>1990</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[Virtual Boy](#nintendo-vb)</sub>          | <sub>1995</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[Nintendo 64](#nintendo-n64)</sub>         | <sub>1996</sub> | <sub>No-Intro</sub> |
| <sub>Nintendo</sub> | <sub>[Nintendo 64 DD](#nintendo-n64dd)</sub>    | <sub>1996</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[SG-1000](#sega-sg1000)</sub>              | <sub>1983</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[Master System](#sega-sms)</sub>           | <sub>1985</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[Genesis](#sega-genesis)</sub>             | <sub>1988</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[Game Gear](#sega-gg)</sub>                | <sub>1990</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[Mega CD](#sega-megacd)</sub>              | <sub>1991</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[PICO](#sega-pico)</sub>                   | <sub>1993</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[32X](#sega-32x)</sub>                     | <sub>1994</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[Saturn](#sega-saturn)</sub>               | <sub>1994</sub> | <sub>No-Intro</sub> |
| <sub>SEGA</sub>     | <sub>[Dreamcast](#sega-dc)</sub>                | <sub>1998</sub> | <sub>No-Intro</sub> |
| <sub>SNK</sub>      | <sub>[Neo Geo Pocket](#snk-ngp)</sub>           | <sub>1998</sub> | <sub>n/a</sub> |
| <sub>SNK</sub>      | <sub>[Neo Geo Pocket Color](#snk-ngpc)</sub>    | <sub>1999</sub> | <sub>n/a</sub> |
| <sub>SONY</sub>     | <sub>[SONY Playstation](#sony-psx)</sub>        | <sub>1994</sub> | <sub>No-Intro</sub> |
| <sub>SONY</sub>     | <sub>[SONY PSP](#sony-psp)</sub>                | <sub>2004</sub> | <sub>No-Intro</sub> |

<a name="atari-2600"></a>
***
### Atari 2600 ###

#### Retroarch

 * [Stella core INFO file]. ROM extensions: `a26`, `bin`. Supports loading ZIP files.

[Stella core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/stella_libretro.info

[Atari 2600 Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Atari - Atari 2600 - Retroarch.xml)


#### MAME

To be completed.

<a name="atari-5200"></a>
***
### Atari 5200 ###

#### Retroarch

 * [Atari800 core INFO file]. Atari800 core supports loading `zip` files.
 * Atari800 core requires BIOS `5200.rom` (MD5 `281f20ea4320404ec820fb7ec0693b38`).
   This BIOS can be found on MAME machine `a5200.zip`.

[Atari800 core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/atari800_libretro.info

[Atari 5200 Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Atari - Atari 5200 - Retroarch.xml)


<a name="atari-7800"></a>
***
### Atari 7800 ###

#### Retroarch

 * [ProSystem core INFO file]. ProSystem core loads ZIP files?
 * ProSystem core optional BIOS `7800 BIOS (U).rom` (MD5 `0763f1ffb006ddbe32e52d497ee848ae`).
   This BIOS can be found on MAME machine `a7800.zip` as `7800.u7`.

[ProSystem core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/prosystem_libretro.info

[Atari 7800 Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Atari - Atari 7800 - Retroarch.xml)


<a name="atari-lynx"></a>
***
### Atari Lynx ###

#### Retroarch

 * [Beetle Lynx core INFO file]. Beetle Lynx core loads ZIP files?
 * Beetle Lynx core requires BIOS `lynxboot.img` (MD5 fcd403db69f54290b51035d82f835e7b).
   This BIOS can be found on MAME machine `lynx.zip` as `lynxa.bin`.
 * [Handy core INFO file]. The BIOS is optional in Handy core.

[Beetle Lynx core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_lynx_libretro.info
[Handy core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/handy_libretro.info

[Atari Lynx Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Atari - Atari Lynx - Retroarch.xml)


<a name="atari-jaguar"></a>
***
### Atari Jaguar ###

#### Retroarch

 * [Virtual Jaguar core INFO file]. Virtual Jaguar core loads ZIP files?

[Virtual Jaguar core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/virtualjaguar_libretro.info

[Atari Jaguar Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Atari - Atari Jaguar - Retroarch.xml)


<a name="con-odyssey2"></a>
***
### Magnavox Odyssey2 ###

#### Retroarch

 * [O2EM core INFO file].
 * O2EM core requires BIOS `o2rom.bin` (MD5 562d5ebf9e030a40d6fabfc2f33139fd).

[O2EM core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/o2em_libretro.info

[Magnavox Odyssey2 Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Consoles - Magnavox Odyssey2 - Retroarch.xml)


<a name="con-coleco"></a>
***
### Colecovision ###

#### Retroarch

 * [blueMSX core INFO file].

[blueMSX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/bluemsx_libretro.info

[Colecovision Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Consoles - Colecovision - Retroarch.xml)


<a name="con-videopac"></a>
***
### Philips Videopac+ ###

#### Retroarch

 * [O2EM core INFO file].
 * O2EM core requires BIOS `c52.bin` (MD5 xxxxx) and
   BIOS `g7400.bin` (MD5 xxxxx) and
   BIOS `jopac.bin` (MD5 xxxxx).
 * There is a discrepancy in BIOS file names in [O2EM core INFO file]!

[O2EM core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/o2em_libretro.info

[Philips Videopac+ Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Consoles - Philips Videopac+ - Retroarch.xml)


<a name="con-3do"></a>
***
### 3DO ###

#### Retroarch

 * [4DO core INFO file].
 * 4DO core requires BIOS `panafz10.bin` (MD5 51f2f43ae2f3508a14d9f56597e2d3ce).

[4DO core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/4do_libretro.info

[3DO Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Consoles - 3DO - Retroarch.xml)


<a name="con-wswan"></a>
***
### Bandai WonderSwan ###

#### Retroarch

 * [Beetle WonderSwan core INFO file].

[Beetle WonderSwan core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_wswan_libretro.info

[Bandai WonderSwan Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Consoles - Bandai WonderSwan - Retroarch.xml)


<a name="con-wswancolor"></a>
***
### Bandai WonderSwan Color ###

#### Retroarch

 * [Beetle WonderSwan core INFO file].

[Beetle WonderSwan core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_wswan_libretro.info

[Bandai WonderSwan Color Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Consoles - Bandai WonderSwan Color - Retroarch.xml)


<a name="nec-pcengine"></a>
***
### NEC PC Engine ###

#### Retroarch

* [Beetle PCE Fast core INFO file]. ROM extensions: `pce`, `cue`, `ccd`, `iso`, `img`, `bin`.
  Beetle PCE Fast core supports loading ZIP files.
* Beetle PCE Fast core requires BIOS `syscard3.pce` (MD5 `ff1a674273fe3540ccef576376407d1d`).

[Beetle PCE Fast core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_pce_fast_libretro.info

[PC Engine Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/NEC PC Engine - Retroarch.xml)


<a name="nec-pcenginecd"></a>
***
### NEC PC Engine CD-ROM2 ###

#### Retroarch

 * [Beetle PCE Fast core INFO file]. ROM extensions: `pce`, `cue`, `ccd`, `iso`, `img`, `bin`.
    Beetle PCE Fast core supports loading ZIP files.
 * Beetle PCE Fast core requires BIOS `syscard3.pce` (MD5 `ff1a674273fe3540ccef576376407d1d`).

[Beetle PCE Fast core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_pce_fast_libretro.info

[PC Engine CD-ROM2 Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/NEC PC Engine CD-ROM2 - Retroarch.xml)


<a name="nec-sg"></a>
***
### NEC SuperGrafx ###

#### Retroarch

 * [Beetle SGX core INFO file]. ROM extensions: `pce`, `sgx`, `cue`, `ccd`. 
   Beetle SGX core supports loading ZIP files.
 * Beetle SGX core requires BIOS `syscard3.pce` (MD5 `ff1a674273fe3540ccef576376407d1d`).

[Beetle SGX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_supergrafx_libretro.info

[SuperGrafx Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/NEC SuperGrafx - Retroarch.xml)


<a name="nec-pcfx"></a>
***
### NEC PC-FX ###

#### Retroarch

 * [Beetle PC-FX core INFO file]. Beetle PC-FX core ROM extensions: `cue`, `ccd`, `toc`.
 * Beetle PC-FX core requires BIOS `pcfx.rom` (MD5 `08e36edbea28a017f79f8d4f7ff9b6d7`).

[Beetle PC-FX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_pcfx_libretro.info

[PC-FX Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/NEC PC-FX - Retroarch.xml)


<a name="nintendo-gb"></a>
***
### Nintendo Game Boy ###

#### Retroarch

 * [Gambatte core INFO file]. Gambatte core ROM extensions: `gb`, `gbc`, `dmg`.
 * Gambatte core optional BIOS `gb_bios.bin` (MD5 `32fbbd84168d3482956eb3c5051637f5`).
 * [mGBA core INFO file]. mGBA core ROM extensions: `gb`, `gbc`, `gba`

[Gambatte core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/gambatte_libretro.info
[mGBA core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mgba_libretro.info

[GameBoy Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo GameBoy - Retroarch.xml)


<a name="nintendo-gbcolor"></a>
***
### Nintendo Game Boy Color ###

#### Retroarch

 * [Gambatte core INFO file]. Gambatte core ROM extensions: `gb`, `gbc`, `dmg`.
 * Gambatte core optional BIOS `gbc_bios.bin` (MD5 `dbfce9db9deaa2567f6a84fde55f9680`).
 * [mGBA core INFO file]. mGBA core ROM extensions: `gb`, `gbc`, `gba`.

[Gambatte core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/gambatte_libretro.info
[mGBA core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mgba_libretro.info

[GameBoy Color Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo GameBoy Color - Retroarch.xml)


<a name="nintendo-gba"></a>
***
### Nintendo Game Boy Advance ###

#### Retroarch

 * [VBA-M core INFO file]. VBA-M core ROM extensions: `gba`.
 * [Meteor core INFO file].
 * [mGBA core INFO file]. mGBA core ROM extensions: `gb`, `gbc`, `gba`.
 * mGBA core optional BIOS `gba_bios.bin` (MD5 `a860e8c0b6d573d191e4ec7db1b1e4f6`).
 * [VBA-M core INFO file]. VBA-M core ROM extensions: `gba`.
 * [VBA Next core INFO file]. VBA Next core ROM extensions: `gba`.
 * VBA Next core requires BIOS `gba_bios.bin` (MD5 `a860e8c0b6d573d191e4ec7db1b1e4f6`).

[VBA-M core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/vbam_libretro.info
[Meteor core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/meteor_libretro.info
[mGBA core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mgba_libretro.info
[VBA Next core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/vba_next_libretro.info

[GameBoy Advance Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo GameBoy Advance - Retroarch.xml)


<a name="nintendo-pokemini"></a>
***
### Nintendo Pokemon Mini ###

#### Retroarch

 * [PokeMini core INFO file]. PokeMini core ROM extensions: `min`.
 * PokeMini core requires BIOS `bios.min` (MD5 `1e4fb124a3a886865acb574f388c803d `).

[PokeMini core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/pokemini_libretro.info

[Pokemon Mini Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo Pokemon Mini - Retroarch.xml)


<a name="nintendo-ds"></a>
***
### Nintendo DS ###

#### Retroarch

 * [DeSmuME core INFO file]. DeSmuME core ROM extensions: `nds`, `bin`.
 * [melonDS core INFO file]. melonDS core ROM extensions: `nds`.

[DeSmuME core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/desmume_libretro.info
[melonDS core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/melonds_libretro.info

[Nintendo DS Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo DS - Retroarch.xml)


<a name="nintendo-nes"></a>
***
### Nintendo NES ###

#### Retroarch

 * [FCEUmm core INFO file]. FCEUmm core ROM extensions: `fds`, `nes`, `unif`.
 * [Nestopia core INFO file]. Nestopia core ROM extensions: `nes`, `fds`, `unf`, `unif`.
 * [QuickNES core INFO file]. QuickNES core ROM extensions: `nes`.


[FCEUmm core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/fceumm_libretro.info
[Nestopia core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/nestopia_libretro.info
[QuickNES core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/quicknes_libretro.info

[NES Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo NES - Retroarch.xml)


<a name="nintendo-FDS"></a>
***
### Nintendo FDS (Famicom Disk System) ###

#### Retroarch

 * [FCEUmm core INFO file]. FCEUmm core ROM extensions: `fds`, `nes`, `unif`.
 * FCEUmm core requires BIOS `disksys.rom` (MD5 `ca30b50f880eb660a320674ed365ef7a `).
 * [Nestopia core INFO file]. Nestopia core ROM extensions: `nes`, `fds`, `unf`, `unif`.
 * Nestopia core requires BIOS `disksys.rom` (MD5 `ca30b50f880eb660a320674ed365ef7a `).

[FCEUmm core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/fceumm_libretro.info
[Nestopia core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/nestopia_libretro.info

[FDS Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo FDS - Retroarch.xml)


<a name="nintendo-snes"></a>
***
### Nintendo SNES ###

#### Retroarch

 * [bsnes/higan Balanced core INFO file]. bsnes/higan Balanced core ROM extensions: `sfc`, `smc`, `bml`.
 * bsnes/higan Balanced core has a lot of optional BIOSes.
 * [Beetle bsnes core INFO file]. Beetle bsnes core ROM extensions: `smc`, `fig`, `bs`, `st`, `sfc`.

[bsnes/higan Balanced core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/bsnes_balanced_libretro.info
[Beetle bsnes core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_snes_libretro.info

[SNES Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo SNES - Retroarch.xml)


<a name="nintendo-vb"></a>
***
### Nintendo Virtual Boy ###

#### Retroarch

 * [Beetle VB core INFO file]. Beetle VB core ROM extensions: `vb`, `vboy`, `bin`.

[Beetle VB core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_vb_libretro.info

[SNES Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo SNES - Retroarch.xml)


<a name="nintendo-n64"></a>
***
### Nintendo 64 ###

#### Retroarch

 * [Mupen64Plus OpenGL core INFO file]. Mupen64Plus OpenGL core ROM extensions: `n64`, `v64`, `z64`, `bin`, `u1`, `ndd`.
 * [ParaLLEl N64 core INFO file]. ParaLLEl N64 core ROM extensions: `n64`, `v64`, `z64`, `bin`, `u1`, `ndd`.

[Mupen64Plus OpenGL core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mupen64plus_libretro.info
[ParaLLEl N64 core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/parallel_n64_libretro.info

[Nintendo 64 Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo 64 - Retroarch.xml)


<a name="nintendo-n64dd"></a>
***
### Nintendo 64 DD ###

#### Retroarch

 * [Mupen64Plus OpenGL core INFO file]. Mupen64Plus OpenGL core ROM extensions: `n64`, `v64`, `z64`, `bin`, `u1`, `ndd`
 * [ParaLLEl N64 core INFO file]. ParaLLEl N64 core ROM extensions: `n64`, `v64`, `z64`, `bin`, `u1`, `ndd`.
 * ParaLLEl N64 core optinal BIOS `64DD_IPL.bin` (MD5 `8d3d9f294b6e174bc7b1d2fd1c727530`).

[Mupen64Plus OpenGL core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mupen64plus_libretro.info
[ParaLLEl N64 core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/parallel_n64_libretro.info

[Nintendo 64 DD Retroarch XML](https://github.com/Wintermute0110/AEL-asset-library/blob/master/autoconfig-linux-console/Nintendo 64 DD - Retroarch.xml)


<a name="sega-sg1000"></a>
***
### SEGA SG-1000 ###

#### Retroarch

 * [Genesis Plus GX core INFO file]. ROM extensions: `mdx`, `md`, `smd`, `gen`, `bin`, `cue`, `iso`, `sms`, `gg`, `sg`.
 * [blueMSX core INFO file]. ROM extensions: `rom`, `ri`, `mx1`, `mx2`, `col`, `dsk`, `sg`, `sc`.

[Genesis Plus GX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/genesis_plus_gx_libretro.info
[blueMSX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/bluemsx_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>SG-1000 (Retroarch)</name>
  <platform>Sega 32X</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/genesis_plus_gx_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra>-L /home/kodi/bin/libretro/bluemsx_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-32x/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-32x</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-sms"></a>
***
### SEGA Master System ###

#### Retroarch

 * [Genesis Plus GX core INFO file]. ROM extensions: `mdx`, `md`, `smd`, `gen`, `bin`, `cue`, `iso`, `sms`, `gg`, `sg`.
 * [PicoDrive core INFO file]. ROM extensions: `bin`, `gen`, `smd`, `md`, `32x`, `cue`, `iso`, `sms`.

[Genesis Plus GX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/genesis_plus_gx_libretro.info
[PicoDrive core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/picodrive_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<launcher>
  <category>SEGA</category>
  <name>SMS (Retroarch)</name>
  <platform>Sega Master System/Mark III</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/genesis_plus_gx_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra>-L /home/kodi/bin/libretro/picodrive_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-sms/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-sms</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```

#### MAME

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>SMS (MAME)</name>
  <platform>Sega Master System/Mark III</platform>
  <application>/usr/games/mame</application>
  <args>sms -cart &quot;$rom$&quot;</args>
  <args_extra>smspal -cart &quot;$rom$&quot;</args_extra>
  <args_extra>smsj -cart &quot;$rom$&quot;</args_extra>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-sms/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-sms</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```

<a name="sega-gg"></a>
***
### SEGA Game Gear ###

#### Retroarch

 * [Genesis Plus GX core INFO file]. ROM extensions: `mdx`, `md`, `smd`, `gen`, `bin`, `cue`, `iso`, `sms`, `gg`, `sg`.

[Genesis Plus GX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/genesis_plus_gx_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>Game Gear (Retroarch)</name>
  <platform>Sega Game Gear</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/genesis_plus_gx_libretro.so -f -v &quot;$rom$&quot;</args>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-gg/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-gg</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-genesis"></a>
***
### SEGA Genesis / Mega Drive ###

#### Retroarch

 * [Genesis Plus GX core INFO file]. ROM extensions: `mdx`, `md`, `smd`, `gen`, `bin`, `cue`, `iso`, `sms`, `gg`, `sg`.
 * [PicoDrive core INFO file]. ROM extensions: `bin`, `gen`, `smd`, `md`, `32x`, `cue`, `iso`, `sms`.
 * [BlastEm core INFO file]. ROM extensions: `md`, `bin`, `smd`.

[Genesis Plus GX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/genesis_plus_gx_libretro.info
[PicoDrive core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/picodrive_libretro.info
[BlastEm core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/blastem_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>Genesis (Retroarch)</name>
  <platform>Sega MegaDrive/Genesis</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/genesis_plus_gx_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra>-L /home/kodi/bin/libretro/picodrive_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <args_extra>-L /home/kodi/bin/libretro/blastem_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-genesis/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-genesis</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-megacd"></a>
***
### SEGA MegaCD / Sega CD ###

#### Retroarch

 * [Genesis Plus GX core INFO file]. ROM extensions: `mdx`, `md`, `smd`, `gen`, `bin`, `cue`, `iso`, `sms`, `gg`, `sg`.
 * Genesis Plus GX core requires BIOS `bios_CD_E.bin` and requires BIOS `bios_CD_U.bin` and
   requires BIOS `bios_CD_J.bin`.
 * [PicoDrive core INFO file]. ROM extensions: `bin`, `gen`, `smd`, `md`, `32x`, `cue`, `iso`, `sms`.
 * PicoDrive core requires BIOS `bios_CD_E.bin` (MD5 `e66fa1dc5820d254611fdcdba0662372`) and
   requires BIOS `bios_CD_U.bin` (MD5 `2efd74e3232ff260e371b99f84024f7f`) and
   requires BIOS `bios_CD_J.bin` (MD5 `278a9397d192149e84e820ac621a8edd`).

[Genesis Plus GX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/genesis_plus_gx_libretro.info
[PicoDrive core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/picodrive_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>Mega CD (Retroarch)</name>
  <platform>Sega MegaCD</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/genesis_plus_gx_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra>-L /home/kodi/bin/libretro/picodrive_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <romext>cue|iso</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-megacd/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-megacd</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-pico"></a>
***
### SEGA PICO

#### Retroarch

 * [Genesis Plus GX core INFO file]. ROM extensions: `mdx`, `md`, `smd`, `gen`, `bin`, `cue`, `iso`, `sms`, `gg`, `sg`.
 * [PicoDrive core INFO file]. ROM extensions: `bin`, `gen`, `smd`, `md`, `32x`, `cue`, `iso`, `sms`.

[Genesis Plus GX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/genesis_plus_gx_libretro.info
[PicoDrive core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/picodrive_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>PICO (Retroarch)</name>
  <platform>Sega MegaDrive/Genesis</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/genesis_plus_gx_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra>-L /home/kodi/bin/libretro/picodrive_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-pico/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-pico</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-32x"></a>
***
### SEGA 32X

#### Retroarch

  * [PicoDrive core INFO file]. ROM extensions: `bin`, `gen`, `smd`, `md`, `32x`, `cue`, `iso`, `sms`.

[PicoDrive core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/picodrive_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>32X (Retroarch)</name>
  <platform>Sega 32X</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/picodrive_libretro.so -f -v &quot;$rom$&quot;</args>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-32x/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-32x</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-saturn"></a>
***
### SEGA Saturn

#### Retroarch

 * [Beetle Saturn core INFO file]. ROM extensions: `cue`, `toc`, `m3u`, `ccd`.
 * Beetle Saturn core requires BIOS `sega_101.bin` (MD5 `85ec9ca47d8f6807718151cbcca8b964`) and
   BIOS `mpr-17933.bin` (MD5 `3240872c70984b6cbfda1586cab68dbe`) and
 * [Yabause core INFO file]. ROM extensions: `bin`, `cue`, `iso`.
 * Yabause core optional BIOS `saturn_bios.bin` (MD5 `af5828fdff51384f99b3c4926be27762`).

[Beetle Saturn core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_saturn_libretro.info
[Yabause core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/yabause_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>Saturn (Retroarch)</name>
  <platform>Sega Saturn</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/mednafen_saturn_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra>-L /home/kodi/bin/libretro/yabause_libretro.so -f -v &quot;$rom$&quot;</args_extra>
  <romext>cue</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-saturn/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-saturn</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sega-dc"></a>
***
### SEGA Dreamcast

#### Retroarch

 * [Reicast core INFO file]. ROM extensions: `cdi`, `gdi`, `chd`, `cue`.
 * Reicast core requires BIOS `dc/dc_boot.bin` (MD5 `e10c53c2f8b90bab96ead2d368858623`) and
   BIOS `dc/dc_flash.bin` (MD5 `0a93f7940c455905bea6e392dfde92a4`) and

[Reicast core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/reicast_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SEGA</category>
  <name>Dreamcast (Retroarch)</name>
  <platform>Sega Dreamcast</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/reicast_libretro.so -f -v &quot;$rom$&quot;</args>
  <romext>cdi|gdi|chd|cue</romext>
  <rompath>/home/kodi/AEL-ROMs/sega-dreamcast/</rompath>
  <path_assets>/home/kodi/AEL-assets/sega-dreamcast</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="snk-ngp"></a>
***
### Neo Geo Pocket ###

#### Retroarch

 * [Beetle NeoPop core INFO file]. Beetle NeoPop core ROM extensions: `ngp`, `ngc`.

[Beetle NeoPop core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_ngp_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SNK</category>
  <name>NeoGeo Pocket</name>
  <platform>SNK Neo Geo Pocket</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/mednafen_ngp_libretro.so -f -v &quot;$rom$&quot;</args>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/snk-ngp/</rompath>
  <path_assets>/home/kodi/AEL-assets/snk-ngp/</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="snk-ngpc"></a>
***
### Neo Geo Pocket Color ###

#### Retroarch

 * [Beetle NeoPop core INFO file]. Beetle NeoPop core ROM extensions: `ngp`, `ngc`.

[Beetle NeoPop core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_ngp_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SNK</category>
  <name>NeoGeo Pocket Color</name>
  <platform>SNK Neo Geo Pocket Color</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/mednafen_ngp_libretro.so -f -v &quot;$rom$&quot;</args>
  <romext>zip</romext>
  <rompath>/home/kodi/AEL-ROMs/snk-ngpc/</rompath>
  <path_assets>/home/kodi/AEL-assets/snk-ngpc/</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sony-psx"></a>
***
### SONY Playstation ###

#### Retroarch

 *  [Beetle PSX core INFO file]. Beetle PSX core ROM extensions: `cue`, `toc`, `m3u`, `ccd`, `exe`, `pbp`.
 * Beetle PSX core requires BIOS `scph5500.bin` (MD5 `8dd7d5296a650fac7319bce665a6a53c`), 
   BIOS `scph5501.bin` (MD5 `490f666e1afb15b7362b406ed1cea246`) and
   BIOS `scph5502.bin` (MD5 `32736f17079d0b2b7024407c39bd3050`).

[Beetle PSX core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/mednafen_psx_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SONY</category>
  <name>PlayStation (Retroarch)</name>
  <platform>Sony PlayStation</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/mednafen_psx_libretro.so -f -v &quot;$rom$&quot;</args>
  <romext>cue|m3u</romext>
  <rompath>/home/kodi/AEL-ROMs/sony-psx/</rompath>
  <path_assets>/home/kodi/AEL-assets/sony-psx</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```


<a name="sony-psp"></a>
***
### SONY PSP ###

#### Retroarch

 * [PPSSPP core INFO file]. PPSSPP core ROM extensions: `elf`, `iso`, `cso`, `prx`, `pbp`.
 * PPSSPP core requires PPSSPP requires the asset files, lang folder, and flash0 folder inside 
   the `system\PPSSPP` directory.
  
[PPSSPP core INFO file]: https://github.com/libretro/libretro-super/blob/master/dist/info/ppsspp_libretro.info

```
<?xml version="1.0" encoding="utf-8" standalone="yes"?>
<advanced_emulator_launcher_configuration>
<launcher>
  <category>SONY</category>
  <name>PSP (Retroarch)</name>
  <platform>Sony PlayStation Portable</platform>
  <application>/home/kodi/bin/retroarch</application>
  <args>-L /home/kodi/bin/libretro/ppsspp_libretro.so -f -v &quot;$rom$&quot;</args>
  <args_extra></args_extra>
  <romext>cue|iso</romext>
  <rompath>/home/kodi/AEL-ROMs/sony-psp/</rompath>
  <path_assets>/home/kodi/AEL-assets/sony-psp</path_assets>
</launcher>
</advanced_emulator_launcher_configuration>
```
