# Provenance

## Game input (not in this repository)

- jack, GameCube `GJCE8P`, SHA-256 of `main.dol`: `744bbf81c8e07f54acfb04bf26d01b1ff2a6ad64083712c5e29de94df2155242`

`build.py` checks the game ID and `main.dol` before it uses a disc.

## Finished programs, version 0.1.0

| System | File | SHA-256 |
| :--- | :--- | :--- |
| Linux x86-64 | `jack-gjce8p-linux-x86_64.run` | `86478b75093e080c7d2c4a38476cb0be0af7cbdf4cf36d8f6e512279fc218205` |
| Windows x64 | `jack-gjce8p-windows-x86_64.exe` | `b28b76d22cfa0287ea8cdc04fce8e498b80892c5adc6b72bd3b839ffb46e79ce` |
| Android arm64 | `jack-gjce8p-android-arm64.apk` | `d4d5928477234d80ab75585446bb2a2a4040d59ad82b7a65e6a97803e44fbf35` |

These record how the programs were made. They don't say how far the game has been played.

## Parts fetched when building

| Part | Source | Revision |
| :--- | :--- | :--- |
| Host | https://github.com/thebabyhippo303/Kami-No-Shinden | `9e01e422b768555d38527932767de7668082ea2d` |
| Renderer | https://github.com/thebabyhippo303/eye-of-providence | `v0.1.16` |
| Lifter | https://github.com/thebabyhippo303/Nimbus-Lifter | `3afce85e80091062fe991789825548c9d95c1408` |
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
