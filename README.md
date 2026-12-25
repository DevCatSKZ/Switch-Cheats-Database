# Switch Cheats Database

**3,579 games · 6,071 builds · 148,025 cheats** (updated 2026-12-25)

Cheat codes for Nintendo Switch games: every game on its own page, every build as its own
file, and ready-made packages.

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

## All-in-one packages

| Package | For | Unpack into |
|---|---|---|
| [atmosphere-cheats.zip](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/atmosphere-cheats.zip) | Switch: Atmosphère, also for EdiZon SE | root of the SD card (contains `atmosphere/`) |
| [breeze-cheats.zip](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/breeze-cheats.zip) | Switch: Breeze | root of the SD card (contains `switch/`) |
| [emulator-cheats.zip](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/emulator-cheats.zip) | Eden, Citron, Suyu, Sudachi, Torzu, Yuzu | data folder of the emulator (contains `load/`) |
| [ryujinx-cheats.zip](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/ryujinx-cheats.zip) | Ryujinx, Ryubing, Kenji-NX, MeloNX | data folder of Ryujinx (contains `mods/contents/`) |
| [database.db](https://github.com/DevCatSKZ/Switch-Cheats-Database/releases/latest/download/database.db) | SQLite database for programs | |

- **Atmosphère or Breeze: you only need one of the two packages.** Atmosphère loads its cheats when
  the game starts, in Breeze you load them yourself with **Load Cheats from file**.
- Atmosphère switches all cheats on by default. To start with everything off, set
  `dmnt_cheats_enabled_by_default = u8!0x0` under `[atmosphere]` in
  `atmosphere/config/system_settings.ini`.
- Atmosphère reads at most 127 cheats per file and 256 code words per cheat. For
  bigger files the Atmosphère package holds the first 127, the Breeze package all of them.
- Breeze finds the files by title ID: turn on **Settings > Use titleid** in Breeze.
- EdiZon SE and other tools that use Atmosphère's cheats work with the Atmosphère files.
- In Ryujinx, turn on the cheats you want in the cheat window of the game. If a game has
  `Master Code` or a similar entry there, turn it on as well.
- A cheat only works with exactly the game version (build ID) it was made for.

## For programs

No login needed.

```text
All games   https://raw.githubusercontent.com/DevCatSKZ/Switch-Cheats-Database/main/index.json
One game    https://raw.githubusercontent.com/DevCatSKZ/Switch-Cheats-Database/main/titles/<TITLE_ID>/game.json
One build   https://raw.githubusercontent.com/DevCatSKZ/Switch-Cheats-Database/main/titles/<TITLE_ID>/cheats/<BUILD_ID>.txt
```

IDs are 16 characters in capitals. `game.json` holds version, credits and cheat names per build.

## Credits

The codes were made by many people of the Switch cheat community; their names are kept in the
files and on the game pages. If a code of yours should be removed, open an issue.

This project is not affiliated with Nintendo. No games, keys or firmware are offered here.
