![PS5 ZSTD & LZ4 Kompatibilitätsliste](banner-de.png)

# PS5 ZSTD & LZ4 Kompatibilitätsliste (Deutsch)

[English](README.md) | **Deutsch**

Deutsche Übersicht, welche PS5-Spiele als ZSTD- oder LZ4-komprimiertes Backup (z. B. `.ffpfsc, .exFAT, .ffpkg, usw.`) laufen.
Die Liste wird laufend mit neuen Testberichten ergänzt.

## Download

**[⬇ Aktuelle PDF herunterladen (Deutsch)](https://github.com/strongt1me/ps5-zstd-kompatibilitaetsliste/releases/latest/download/PS5-ZSTD-LZ4-Kompatibilitaetsliste.pdf)**
· **[⬇ Download latest PDF (English)](https://github.com/strongt1me/ps5-zstd-kompatibilitaetsliste/releases/latest/download/PS5-ZSTD-LZ4-Compatibility-List.pdf)**

Was neu ist, steht im [CHANGELOG](CHANGELOG.de.md). In der PDF sind neue und geänderte Spiele mit
`[NEU]` bzw. `[GEÄNDERT]` markiert und blau hinterlegt.

## Stand: 2026-12-14

220 Spiele

| Status | Anzahl |
|---|---|
| Läuft | 219 |
| Läuft nicht | 1 |
| Widersprüchlich | 0 |
| Unbestätigt | 0 |

- **Läuft**: alle Testberichte erfolgreich
- **Läuft nicht**: alle Testberichte fehlgeschlagen
- **Widersprüchlich**: Berichte mit unterschiedlichem Ergebnis
- **Unbestätigt**: Ergebnis unklar

## Was ist ZSTD?

Zstandard (ZSTD) ist ein verlustfreies Kompressionsverfahren, entwickelt von Yann Collet bei Facebook (heute Meta)
und seit 2016 Open Source. Es komprimiert ähnlich gut wie zlib/gzip, entpackt aber deutlich schneller. Das ist
ideal, wenn Daten zur Laufzeit entpackt werden.

## Was ist LZ4?

LZ4 ist ebenfalls ein verlustfreies Kompressionsverfahren und stammt vom selben Entwickler (Yann Collet).
Es ist auf maximale Geschwindigkeit ausgelegt: LZ4 entpackt noch schneller als ZSTD, komprimiert aber
schwächer, die Dateien werden also größer.

## Warum ist das für die PS5 wichtig?

Spiel-Backups werden mit ZSTD oder LZ4 komprimiert, damit sie weniger Speicherplatz brauchen.
Beim Spielen entpackt ein Emulator für die AMPR-Schnittstelle (ampr-emu bzw. libSceAmpr) die Daten
in Echtzeit. Die Liste zeigt, welche Spiele in dieser komprimierten Form tatsächlich laufen. In der Spalte
„Format“ steht, mit welchem Verfahren getestet wurde.

## Hinweis zur Firmware (Spalte „FW“)

Die Spalte „FW“ nennt die PS5-Firmware, mit der getestet wurde. Bei den Berichten von muxi ist das 4.03, bei den
Berichten von carljhonsen317 11.00 (Angabe der Tester). Ein Stern (*) heißt: nur für einen Teil der Berichte des Spiels bekannt. Ein „–“ heißt, dass sie nicht bekannt ist.

## Hinweis zu den Tests von muxi

muxi packt alle Titel grundsätzlich im exFAT-Image-Format. Das spielt für die Funktion eines Titels zwar keine Rolle,
ist aber erwähnenswert.

## Quelle und Lizenz

Grundlage ist die PS5 ZSTD Compatibility Database von Theweil (Lizenz
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)). Die Seite ist seit Dezember 2026 offline; ihr letzter hier
übernommener Stand liegt in `data/base.json`. Gegenüber dem Original wurden die Hinweise aus dem Chinesischen
übersetzt, Einträge zusammengefasst und eigene Testberichte ergänzt. Neue Berichte stehen in `data/manual.json`.
Sie stammen von Testern der Liste und aus den Issues von
[ampr-emu-ng](https://github.com/quer3q/ampr-emu-ng/issues). Tester-Nicknames stehen im Original.

Gebaut mit `python build.py` (benötigt `reportlab`).
