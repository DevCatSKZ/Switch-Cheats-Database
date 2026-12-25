# Switch Cheats Database

**3,579 games · 6,071 builds · 148,025 cheats** (updated 2026-12-25)

Cheat codes for Nintendo Switch and Nintendo Switch 2 games: every game on its own page, every
build as its own file, and ready-made packages for each console and emulator.

- **Switch 1:** 3,574 games · 6,066 builds · 147,949 cheats
- **Switch 2:** 5 games · 5 builds · 76 cheats

[Packages](#packages) · [Switch 2 games](#switch-2-games) · [All games](#games) · [For programs](#for-programs)

## Packages

| For | Switch 1 + 2 | Switch 1 only | Switch 2 only | Unpack into |
|---|---|---|---|---|
| **Atmosphère**, also for EdiZon SE | [all games](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/atmosphere-cheats.zip) | [Switch 1](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch1-atmosphere-cheats.zip) | – | root of the SD card |
| **Breeze** | [all games](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/breeze-cheats.zip) | [Switch 1](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch1-breeze-cheats.zip) | – | root of the SD card |
| **Switch 2 with kaiHEN** (cheat modules such as KaiCheat) | [all games](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/kaihen-cheats.zip) | [Switch 1](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch1-kaihen-cheats.zip) | [Switch 2](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch2-kaihen-cheats.zip) | root of the SD card |
| **Emulators**: Eden, Citron, Suyu, Sudachi, Torzu, Yuzu; for Switch 2 games Lichii | [all games](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/emulator-cheats.zip) | [Switch 1](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch1-emulator-cheats.zip) | [Switch 2](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch2-emulator-cheats.zip) | data folder of the emulator (the one with `load/`) |
| **Ryujinx**, Ryubing, Kenji-NX, MeloNX | [all games](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/ryujinx-cheats.zip) | [Switch 1](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/switch1-ryujinx-cheats.zip) | – | data folder of Ryujinx (the one with `mods/`) |

Atmosphère, Breeze and Ryujinx have no package with Switch 2 games only, because they do not run Switch 2 games.

- **Pick one column and one row.** The packages of a row hold the same files, only for other games.
- A cheat only works with exactly the game version (build ID) it was made for.

### Switch 1

- **Atmosphère or Breeze: you only need one of the two.** Atmosphère loads its cheats when
  the game starts, in Breeze you load them yourself with **Load Cheats from file**.
- Atmosphère switches all cheats on by default. To start with everything off, set
  `dmnt_cheats_enabled_by_default = u8!0x0` under `[atmosphere]` in
  `atmosphere/config/system_settings.ini`.
- Atmosphère reads at most 127 cheats per file and 256 code words per cheat. For
  bigger files the Atmosphère package holds the first 127, the Breeze package all of them.
- Breeze finds the files by title ID: turn on **Settings > Use titleid** in Breeze.
- EdiZon SE and other tools that use Atmosphère's cheats work with the Atmosphère files.

### Switch 2

- Switch 1 games need the same cheats on the Switch 2 as on the Switch 1.
- A Switch 2 Edition needs its own cheats, those of the Switch 1 version do not fit.
- The package holds cheat files only. The cheat module has to be set up for each game; KaiCheat
  reads at most 256 cheats per file.
- The Switch 2 packages follow the folders these tools document. They have not been tested on a
  console or in a Switch 2 emulator yet; please open an issue if something does not work.

### Emulators

- In Ryujinx, turn on the cheats you want in the cheat window of the game. If a game has
  `Master Code` or a similar entry there, turn it on as well.

## Switch 2 games

| Game | Builds | Cheats |
|---|---:|---:|
| [Fast Fusion](titles/040041E0212AE000/README.md) | 1 | 2 |
| [Hyrule Warriors: Age of Imprisonment](titles/04003F40232DE000/README.md) | 1 | 7 |
| [Pokémon Pokopia](titles/0400A3A01EE4C000/README.md) | 1 | 11 |
| [The Legend of Zelda: Ocarina of Time](titles/0400486024DEC000/README.md) | 1 | 47 |
| [Xenoblade Chronicles: Definitive Edition – Nintendo Switch 2 Edition](titles/0400FF500E34A001/README.md) | 1 | 9 |

Few cheats for Switch 2 games are public so far. Their title IDs start with `04`.

## Games

[**0-9**](games/0-9.md) · [**A**](games/A.md) · [**B**](games/B.md) · [**C**](games/C.md) · [**D**](games/D.md) · [**E**](games/E.md) · [**F**](games/F.md) · [**G**](games/G.md) · [**H**](games/H.md) · [**I**](games/I.md) · [**J**](games/J.md) · [**K**](games/K.md) · [**L**](games/L.md) · [**M**](games/M.md) · [**N**](games/N.md) · [**O**](games/O.md) · [**P**](games/P.md) · [**Q**](games/Q.md) · [**R**](games/R.md) · [**S**](games/S.md) · [**T**](games/T.md) · [**U**](games/U.md) · [**V**](games/V.md) · [**W**](games/W.md) · [**X**](games/X.md) · [**Y**](games/Y.md) · [**Z**](games/Z.md)

| Most cheats | Builds | Cheats |
|---|---:|---:|
| [Pokémon Scarlet](titles/0100A3D008C5C000/README.md) | 12 | 8,039 |
| [Pokémon Violet](titles/01008F6008C5E000/README.md) | 12 | 7,505 |
| [Pokémon Legends: Z-A](titles/0100F43008C44000/README.md) | 6 | 7,287 |
| [Animal Crossing: New Horizons](titles/01006F8002326000/README.md) | 34 | 4,803 |
| [Monster Hunter Rise](titles/0100B04011742000/README.md) | 37 | 2,359 |
| [Pokémon Sword](titles/0100ABF008968000/README.md) | 9 | 2,196 |
| [Pokémon Brilliant Diamond](titles/0100000011D90000/README.md) | 8 | 1,836 |
| [STORY OF SEASONS: Pioneers of Olive Town](titles/010082E012A84000/README.md) | 8 | 1,722 |
| [The Legend of Zelda™: Tears of the Kingdom](titles/0100F2C0115B6000/README.md) | 11 | 1,598 |
| [Diablo III: Eternal Collection](titles/01001B300B9BE000/README.md) | 21 | 1,538 |
| [Pokémon Shield](titles/01008DB008C2C000/README.md) | 10 | 1,462 |
| [Xenoblade Chronicles™ 3](titles/010074F013262000/README.md) | 9 | 1,339 |
| [Cult of the Lamb](titles/01002E7016C46000/README.md) | 18 | 1,163 |
| [DRAGON BALL Z : KAKAROT + A NEW POWER AWAKENS SET](titles/010051C0134F8000/README.md) | 14 | 1,083 |
| [CRISIS CORE –FINAL FANTASY VII– REUNION](titles/01004BC0166CC000/README.md) | 5 | 1,021 |

## For programs

No login needed.

```text
All games   https://raw.githubusercontent.com/DevCatSKZ/Switch-Cheats-Database/main/index.json
One game    https://raw.githubusercontent.com/DevCatSKZ/Switch-Cheats-Database/main/titles/<TITLE_ID>/game.json
One build   https://raw.githubusercontent.com/DevCatSKZ/Switch-Cheats-Database/main/titles/<TITLE_ID>/cheats/<BUILD_ID>.txt
Database    https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/database.db
```

IDs are 16 characters in capitals. `game.json` holds version, credits and cheat names per build.
`console` is `Switch` or `Switch 2`.

## Credits

The codes were made by many people of the Switch cheat community; their names are kept in the
files and on the game pages. If a code of yours should be removed, open an issue.

This project is not affiliated with Nintendo. No games, keys or firmware are offered here.
