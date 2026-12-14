![PS5 ZSTD & LZ4 Compatibility List](banner-en.png)

# PS5 ZSTD & LZ4 Compatibility List

**English** | [Deutsch](README.de.md)

Overview of which PS5 games run as ZSTD- or LZ4-compressed backups (e.g. `.ffpfsc, .exFAT, .ffpkg`).
The list is extended as new test reports come in.

## Download

**[⬇ Download latest PDF (English)](https://github.com/strongt1me/ps5-zstd-kompatibilitaetsliste/releases/latest/download/PS5-ZSTD-LZ4-Compatibility-List.pdf)**
· **[⬇ Aktuelle PDF (Deutsch)](https://github.com/strongt1me/ps5-zstd-kompatibilitaetsliste/releases/latest/download/PS5-ZSTD-LZ4-Kompatibilitaetsliste.pdf)**

See the [CHANGELOG](CHANGELOG.md) for what is new. In the PDF, new and changed games are marked
`[NEW]` / `[CHANGED]` and highlighted in blue.

## Status: 2026-12-14

220 games

| Status | Count |
|---|---|
| Works | 219 |
| Does not run | 1 |
| Conflicting | 0 |
| Unconfirmed | 0 |

- **Works**: all test reports successful
- **Does not run**: all test reports failed
- **Conflicting**: reports with different results
- **Unconfirmed**: result unclear

## What is ZSTD?

Zstandard (ZSTD) is a lossless compression algorithm developed by Yann Collet at Facebook (now Meta) and open
source since 2016. It compresses about as well as zlib/gzip but decompresses much faster, which is ideal when
data is unpacked at runtime.

## What is LZ4?

LZ4 is also a lossless compression algorithm by the same author (Yann Collet). It is built for maximum speed:
LZ4 decompresses even faster than ZSTD but compresses less, so the files end up larger.

## Why does this matter for the PS5?

Game backups are compressed with ZSTD or LZ4 to save disk space. While playing, an emulator
for the AMPR interface (ampr-emu / libSceAmpr) decompresses the data in real time. This list shows which games
actually run in this compressed form. The "Format" column states which algorithm was used for the test.

## Note on firmware (column "FW")

The "FW" column shows the PS5 firmware used for the test. For muxi's reports this is 4.03, for carljhonsen317's
reports 11.00 (as stated by the testers). An asterisk (*) means it is known for only some of the game's reports. A "–" means it is unknown.

## Note on muxi's tests

muxi packs all titles as exFAT images. This should not matter for whether a title works, but it is worth mentioning.

## Source and licence

Based on the PS5 ZSTD Compatibility Database by Theweil (licence
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). The site has been offline since December 2026; the last
state taken over is in `data/base.json`. Compared with the original, notes were translated from Chinese, entries were
merged and own test reports were added. New reports are in `data/manual.json`. They come from testers of this list
and from the [ampr-emu-ng](https://github.com/quer3q/ampr-emu-ng/issues) issues. Tester nicknames are as in the
original.

Built with `python build.py` (requires `reportlab`).
