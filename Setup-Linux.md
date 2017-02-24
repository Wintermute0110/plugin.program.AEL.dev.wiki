## Retroarch/Libretro for Linux ##



## Supported systems ##

A detailed list of supported Retroarch cores is on the [Libretro wiki](http://wiki.libretro.com/index.php?title=Main_Page).
Also the [Libretro super information files](https://github.com/libretro/libretro-super/tree/master/dist/info) on Github.

| System | Core name | Core file | ROM extensions | Requires BIOS? |
| :----: | :-------: | :-------: | :------------: | :------------: |
| <sub>Atari 2600</sub>   | <sub>Stella</sub> | <sub>stella_libretro.so</sub> | <sub>a26, bin</sub> | <sub>NO</sub>
| <sub>Atari 5200</sub>   |
| <sub>Atari 7800</sub>   | <sub>ProSystem</sub> | <sub>prosystem_libretro.so</sub> | <sub>a78, bin</sub> | <sub>NO</sub>
| <sub>Atari Jaguar</sub> | <sub>Virtual Jaguar</sub> | <sub>virtualjaguar_libretro.so</sub> | <sub>j64, jag</sub> | <sub>NO</sub>
| <sub>Atari Lynx</sub>   | <sub>Mednafen Handy</sub> | <sub>mednafen_lynx_libretro.so</sub> | <sub>lnx</sub> | <sub>NO</sub>
| <sub>Atari ST</sub>     | <sub>Hatari</sub> | <sub>hatari_libretro.so</sub> | <sub>st, msa, zip</sub> | <sub>YES</sub>
| <sub>NEC PC Engine/TurboGrafx 16</sub> | <sub>Mednafen PCE FAST</sub> | <sub>mednafen_pce_fast_libretro.so</sub> | <sub>pce, cue, ccd, iso, img, bin</sub> |  <sub>YES</sub>
| <sub>NEC PC SuperGrafx</sub>           | <sub>Mednafen PCE FAST</sub> | <sub>mednafen_pce_fast_libretro.so</sub> | <sub>pce, cue, ccd, iso, img, bin</sub> |  <sub>YES</sub>
| <sub>NEC PC-FX</sub>                   | <sub>Mednafen PC-FX</sub> | <sub>mednafen_pcfx_libretro.so</sub> | <sub>cue, ccd, toc</sub> | <sub>YES</sub>
| <sub>Nintendo GameBoy</sub>             | <sub>Gambatte</sub> | <sub>gambatte_libretro.so</sub> | <sub>gb, gbc, dmg</sub> | <sub>NO</sub>
|                                         | <sub>mGBA</sub> | <sub>mgba_libretro.so</sub> | <sub>dmg, gb, gbc, gba</sub> | <sub>NO</sub>
|                                         | <sub>TGB Dual</sub> | <sub>tgbdual_libretro.so</sub> | <sub>gb, gbc, sgb</sub> | <sub>NO</sub>
| <sub>Nintendo GameBoy Color</sub>       | <sub>Gambatte</sub> | <sub>gambatte_libretro.so</sub> | <sub>gb, gbc, dmg</sub> | <sub>NO</sub>
|                                         | <sub>mGBA</sub> | <sub>mgba_libretro.so</sub> | <sub>dmg, gb, gbc, gba</sub> | <sub>NO</sub>
|                                         | <sub>TGB Dual</sub> | <sub>tgbdual_libretro.so</sub> | <sub>gb, gbc, sgb</sub> | <sub>NO</sub>
| <sub>Nintendo GameBoy Advanced</sub>    | <sub>gpSP</sub> | <sub>gpsp_libretro.so</sub> | <sub>gba, bin</sub> | <sub>NO</sub>
|                                         | <sub>Meteor</sub> | <sub>meteor_libretro.so</sub> | <sub>gba</sub> | <sub>NO</sub>
|                                         | <sub>mGBA</sub> | <sub>mgba_libretro.so</sub> | <sub>dmg, gb, gbc, gba</sub> | <sub>NO</sub>
|                                         | <sub>VBA Next</sub> | <sub>vba_next_libretro.so</sub> | <sub>gba</sub> | <sub>NO</sub>
|                                         | <sub>VBA-M</sub> | <sub>vbam_libretro.so</sub> | <sub>gba</sub> | <sub>NO</sub>
| <sub>Nintendo 64</sub>                  | <sub>Mupen64Plus | <sub>mupen64plus_libretro.so</sub> | <sub>n64, v64, z64, bin, u1, ndd</sub> | <sub>NO</sub>
| <sub>Nintendo DS</sub>                  | <sub>DeSmuME</sub> | <sub>desmume_libretro.so</sub> | <sub>nds, bin</sub> | <sub>NO</sub>
| <sub>Nintendo Famicom Disk System</sub> | <sub>FCEUmm</sub> | <sub>fceumm_libretro.so</sub> | <sub>fds, nes, unif</sub> | <sub>NO</sub>
|                                         | <sub>Nestopia UE</sub> | <sub>nestopia_libretro.so</sub> | <sub>fds, nes</sub> | <sub>NO</sub>
| <sub>Nintendo NES</sub>                 | <sub>bnes/Higan</sub> | <sub>bnes_libretro.so</sub> | <sub>nes</sub> | <sub>NO</sub>
|                                         | <sub>FCEUmm</sub> | <sub>fceumm_libretro.so</sub> | <sub>fds, nes, unif</sub> | <sub>NO</sub>
|                                         | <sub>Nestopia UE</sub> | <sub>nestopia_libretro.so</sub> | <sub>fds, nes</sub> | <sub>NO</sub>
|                                         | <sub>QuickNES</sub> | <sub>quicknes_libretro.so</sub> | <sub>nes</sub> | <sub>NO</sub>
| <sub>Nintendo SNES</sub>                | <sub>bsnes Balanced</sub> | <sub>bsnes_balanced_libretro.so</sub> | <sub>sfc, smc, bml</sub> | <sub>NO</sub>
|                                         | <sub>bsnes Performance</sub> | <sub>bsnes_performance_libretro.so</sub> | <sub>sfc, smc, bml</sub> | <sub>NO</sub>
|                                         | <sub>bsnes Accuracy</sub> | <sub>bsnes_accuracy_libretro.so</sub> | <sub>sfc, smc, bml</sub> | <sub>NO</sub>
| <sub>Nintendo Virtual Boy</sub>         | <sub>Mednafen VB</sub> | <sub>mednafen_vb_libretro.so</sub> | <sub>vb, vboy, bin</sub> | <sub>NO</sub>
| <sub>Sega 32X</sub>               | <sub>PicoDrive</sub> | <sub>picodrive_libretro.so</sub> | <sub>bin, gen, smd, md, 32x, cue, iso, sms</sub> | <sub>NO</sub>
| <sub>Sega Game Gear</sub>         | <sub>Genesis Plus GX</sub> | <sub>genesis_plus_gx_libretro</sub> | <sub>mdx, md, smd, gen, bin, cue, iso, sms, gg, sg</sub> | <sub>NO</sub>
| <sub>Sega SG-1000</sub>           | <sub>Genesis Plus GX</sub> | <sub>genesis_plus_gx_libretro.so</sub> | <sub>mdx, md, smd, gen, bin, cue, iso, sms, gg, sg</sub> | <sub>NO</sub>
| <sub>Sega Master System</sub>     | <sub>Genesis Plus GX</sub> | <sub>genesis_plus_gx_libretro.so</sub> | <sub>mdx, md, smd, gen, bin, cue, iso, sms, gg, sg</sub> | <sub>NO</sub>
|                                   | <sub>PicoDrive</sub> | <sub>picodrive_libretro.so</sub> | <sub>bin, gen, smd, md, 32x, cue, iso, sms</sub> | <sub>NO</sub>
| <sub>Sega PICO</sub>              | <sub>Genesis Plus GX</sub> | <sub>genesis_plus_gx_libretro.so</sub> | <sub>mdx, md, smd, gen, bin, cue, iso, sms, gg, sg</sub> | <sub>NO</sub>
| <sub>Sega MegaDrive/Genesis</sub> | <sub>Genesis Plus GX</sub> | <sub>genesis_plus_gx_libretro.so</sub> | <sub>mdx, md, smd, gen, bin, cue, iso, sms, gg, sg</sub> | <sub>NO</sub>
|                                   | <sub>PicoDrive</sub> | <sub>picodrive_libretro.so</sub> | <sub>bin, gen, smd, md, 32x, cue, iso, sms</sub> | <sub>NO</sub> 
| <sub>Sega MegaCD</sub>            | <sub>Genesis Plus GX</sub> | <sub>genesis_plus_gx_libretro.so</sub> | <sub>mdx, md, smd, gen, bin, cue, iso, sms, gg, sg</sub> | <sub>NO</sub>
|                                   | <sub>PicoDrive</sub> | <sub>picodrive_libretro.so</sub> | <sub>bin, gen, smd, md, 32x, cue, iso, sms</sub> | <sub>NO</sub>
| <sub>Sega Saturn</sub>            | <sub>Mednafen Saturn</sub> | <sub>mednafen_saturn_libretro.so</sub> | <sub>cue, toc, m3u, ccd</sub> | <sub>YES</sub>
|                                   | <sub>Yabause</sub> | <sub>yabause_libretro.so</sub> | <sub>bin, cue, iso</sub> | <sub>YES</sub>
| <sub>Sega Dreamcast</sub>         | <sub>Reicast</sub> | <sub>reicast_libretro.so</sub> | <sub>chd, cdi, iso, elf, bin, cue, gdi</sub> | <sub>YES</sub>
| <sub>SNK Neo-Geo Pocket</sub>       | <sub>Mednafen NeoPop</sub> | <sub>mednafen_ngp_libretro.so</sub> | <sub>ngp, ngc</sub>
| <sub>SNK Neo-Geo Pocket Color</sub> | <sub>Mednafen NeoPop</sub> | <sub>mednafen_ngp_libretro.so</sub> | <sub>ngp, ngc</sub>
| <sub>Sony PlayStation</sub> | <sub>Mednafen PSX</sub> | <sub>mednafen_psx_libretro.so</sub> | <sub>cue, toc, m3u, ccd, exe, pbp</sub> | <sub>YES</sub>
|                             | <sub>PCSX ReARMed</sub> | <sub>pcsx_rearmed_libretro.so</sub> | <sub>bin, cue, img, mdf, pbp, toc, cbn, m3u</sub> | <sub>YES</sub>
|                             | <sub>PCSX ReARMed NEON</sub> | <sub>pcsx_rearmed_libretro_neon.so</sub> | <sub>bin, cue, img, mdf, pbp, toc, cbn, m3u</sub> | <sub>YES</sub>
| <sub>Sony PSP</sub>         | <sub>PPSSPP</sub> | <sub>ppsspp_libretro.so</sub> | <sub>elf, iso, cso, prx, pbp</sub> | <sub>NO</sub>
