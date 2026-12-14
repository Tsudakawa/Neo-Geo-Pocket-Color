# Neo Geo Pocket Color MiSTer Core for Game Bub.

SNK's Neo Geo Pocket and Neo Geo Pocket Color on the Game Bub handheld, with battery saves, button remapping, turbo fire and scaling modes including integer and aspect.

This is a port of the MiSTer FPGA core NGPC_MiSTer. All of the console hardware work belongs to the MiSTer core's author, Kitrinx, and the people whose work it builds on. They are credited below. The Game Bub port adapts that core to the Game Bub framework: clocks, memory, saves, audio, video scaling and the settings menu. Ported by Toady M.

Original MiSTer core: https://github.com/MiSTer-devel/NGPC_MiSTer

## Systems

One core plays both consoles:

| System | Year | Publisher |
| --- | --- | --- |
| Neo Geo Pocket (monochrome) | 1998 | SNK |
| Neo Geo Pocket Color | 1999 | SNK |

## Game Bub features

- **Battery saves.** Saves are stored as a `.sav` file next to your game, just like the flash saves on the real cartridge.
- **Video Scale.** Choose 1x (160 x 152), 2x (320 x 304), 3x (480 x 456) or Stretch (505 x 480).
- **Button remapping.** Pick which physical button is NGPC A and which is NGPC B.
- **Turbo fire.** Off, Slow, Medium or Fast, set separately for A and B.
- **Audio volume** from 50% to 200%.
- **Menu pause.** The game pauses while the Game Bub menu is open.
- **Select is the power button.** Handy for games that use it.
- Runs on Game Bub rev 4. No firmware changes are needed.

## Highlights of this Port

- Plays in colour or mono. A colour BIOS and an optional mono BIOS are supported, and you can skip the boot animation.
- Palettes for monochrome games (B&W, Red, Green, Blue, Classic), plus LCD persistence and colour saturation settings.
- The original console CPU, graphics chip and sound chip run as in the MiSTer core.
- A purpose-built SDRAM controller keeps the cartridge, BIOS and save image in the Game Bub's SDRAM.
- High-rate console audio is filtered down to the Game Bub's sample rate with a CIC and FIR filter chain.

## Not included

- The **cheat engine** from the MiSTer core is not part of this build.
- Save states, the MiSTer on-screen display and SNAC are not included.

## Known limitations

- This is an early port. It has had limited testing, so expect rough edges and please report what you find.
- Only Game Bub rev 4 is supported.
- Timing at the console clock and the SDRAM clock phase may need tuning on some boards.
- If **System** or **BIOS language** doesn't seem to take effect, reset the console or reload the game.

## Gamebub Settings Menu

| Setting | Options | Default |
| --- | --- | --- |
| System | NGPC (colour), NGP (mono) | NGPC (colour) |
| BIOS language | English, Japanese | English |
| NGP palette | B&W, Red, Green, Blue, Classic | B&W |
| Skip BIOS animation | on / off | on |
| LCD persistence | on / off | off |
| Saturation | 75%, 50%, 25%, 100% | 75% |
| Palette at frame edge | on / off | off |
| Auto power on | on / off | on |
| Turbo A | Off, Slow, Medium, Fast | Off |
| Turbo B | Off, Slow, Medium, Fast | Off |
| Audio volume | 50% to 200% in 25% steps | 150% |
| A button | A, B, X, Y | A |
| B button | A, B, X, Y | B |
| Video Scale | 1x, 2x, 3x, Stretch | 3x |

## ROMs and BIOS

ROMs and BIOS files are **not included**. You must provide your own legally obtained copies:

- Game ROMs from your own cartridges (`.ngp`, `.ngc` or `.npc`)
- `boot0.rom`, the colour BIOS (required)
- `boot1.rom`, the mono BIOS (optional)

Dump the BIOS files from your own console.

## Installation

- Copy the core folder to your Game Bub SD card as `cores/NGPC`.
- The folder needs `core.json`, `files.json`, `settings.json`, the bitstream `ngpc_rev4.bit`, and your BIOS file(s) `boot0.rom` and `boot1.rom`.
- Put your game ROMs anywhere on the SD card.
- Start the core and choose a ROM. The save file is created the first time the game saves.

## Building

You need the Game Bub framework toolchain: Mill, a JDK, Python with `edalize`, and Vivado. From the `fpga` folder:

```
python scripts/build_core.py ^
  --name NGPC ^
  --target gamebub_rev4 ^
  --build-root build ^
  --core-class ngpc.HandheldNgpc ^
  --additional-file-dirs rtl
```

Adjust the paths and the line continuation character for your shell, then rename the finished bitstream to `ngpc_rev4.bit` if needed.

## Framework changes

Video Scale needs two small additions to the Game Bub framework in `fpga/src/main/scala/platform/handheld/HandheldTop.scala`, so the setting works without new firmware:

- A write-only Video Scale register at `0xF1001020`.
- An alias of that register at `0xE0000000`, because the stock firmware only accepts setting addresses below `0xF0000000`.

## Credits

This core is the work of the people below. Nothing here would exist without them.

**The MiSTer core**
- **Kitrinx** (source file headers: Jamie Blanks) — author of **NGPC_MiSTer**, the Neo Geo Pocket Color core this port is based on, including the console CPU, video, sound and cartridge logic. https://github.com/MiSTer-devel/NGPC_MiSTer

**Also used in this build**
- **Guy Hutchison** — the **TV80** Z80 core used for the sound CPU.
- **Daniel Wallner** — the **T80** VHDL Z80 core that TV80 is based on.
- The **MiSTer-devel team** and **Sorgelig** — the MiSTer framework the original core was written for.
- The **Game Bub** team — the Game Bub framework and firmware.

## Licence

The console code under `fpga/rtl/ngpc/` comes from NGPC_MiSTer and is licensed under the GNU GPL v2. New files written for this port are licensed under GPL-2.0-or-later. The Game Bub framework files keep their own licence, as shown in `fpga/framework/LICENSE`. Neo Geo Pocket is a trademark of SNK, and this project is not affiliated with or endorsed by SNK or Game Bub.

Have Fun!  
-Toady M
