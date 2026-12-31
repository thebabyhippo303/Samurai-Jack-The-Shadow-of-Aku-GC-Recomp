# Provenance

## Game input (not in this repository)

- jack, GameCube `GJCE8P`, SHA-256 of `main.dol`: `744bbf81c8e07f54acfb04bf26d01b1ff2a6ad64083712c5e29de94df2155242`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.5

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `jack-gjce8p-linux-x86_64.run` | `909b3af8e1e84c781f7e50124c2615e3372f4a0e5ab84b893603a1892359ee34` |
| Windows x64 | `jack-gjce8p-windows-x86_64.exe` | `a13a7d17d44a9b3172068f6723996263654c8416f1137db25ba846b07389f9f9` |
| Android arm64 | `jack-gjce8p-android-arm64.apk` | `0dc0b04ebc92d447737a7b0735dc7d4f2c9a8cd533cae7563d6b3eb563ad5da9` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `6d4b5437bf5b5f779dc0931b54af9e8170af176b` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.26` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `66c75eb4c045be1be1324e05ce33ac24fa9ce8c0` |
| SDL 3.4.10 | https://github.com/libsdl-org/SDL | `12b34280415ec8418c864408b93d008a20a6530687ee613d60bfbd20411f2785` (archive SHA-256) |

## Third-party files in this repository

| File | What it is | License |
| :--- | :--- | :--- |
| `launcher/src/stb_truetype.h` | Font drawing, by Sean Barrett | MIT or Unlicense |
| `launcher/src/tnrp_fonts.inc` | The Lato font, by Łukasz Dziedzic | OFL-1.1 |
| `launcher/import/src/launcher/vendor/zstd` | zstd, for compressed discs and the program's own package, by Meta Platforms, Inc. and affiliates | BSD-3-Clause |
| `launcher/import/src/launcher/vendor/lzma` | LZMA SDK, for 7z archives and compressed discs, by Igor Pavlov | LZMA-SDK-9.22 |
| `launcher/import/src/launcher/vendor/bzip2` | bzip2, for compressed discs, by Julian R Seward | bzip2-1.0.6 |
| `launcher/import/src/third_party/unrar` | UnRAR 7.3.2, opens RAR archives. It may not be used to make a RAR archiver, by Alexander Roshal | LicenseRef-UnRAR |

The icons are drawn by a program from the game's name and code. They contain no game art.
