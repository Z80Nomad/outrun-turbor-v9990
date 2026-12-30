# Out Run per turbo R + V9990

> [!WARNING]
> **SERVE UN MSX turbo R CON UNA SCHEDA V9990** (GFX9000, Powergraph, Neo9990...). È una **versione di prova**: la v1.8 è stata provata su macchine vere, le ultime correzioni della v1.9 per ora solo su emulatore.<br><br>**YOU NEED AN MSX turbo R WITH A V9990 CARD** (GFX9000, Powergraph, Neo9990...). This is a **test version**: v1.8 has been tried on real machines, the last fixes in v1.9 only on emulator so far.

*(English below)*

Versione migliorata, amatoriale e gratuita, di Out Run per MSX2 (1988). Paesaggi, auto e partenza sono stati ridisegnati per la V9990, e strada e oggetti si muovono a 60 fotogrammi al secondo.

![Out Run per turbo R e V9990](schermata.png)

> **Qui trovi solo la patch.** La ROM del gioco e i BIOS non sono inclusi: per favore non chiederli e non condividerli qui.

## Scaricare

**[Scarica la v1.9](https://github.com/Z80Nomad/outrun-turbor-v9990/raw/main/OutRun_V9990_v1.9_patch.zip)** (`OutRun_V9990_v1.9_patch.zip`)

**Novità della v1.9:** le canzoni ora sono quelle giuste: Magical Sound Shower, Passing Breeze e Splash Wave. Prima i titoli erano questi, ma due canzoni su tre erano altre. Corretto lo schermo che restava blu dopo il titolo dalla seconda partita. Rivisti gli urti con le altre auto e tolti alcuni difetti nel cielo della prima tappa. Le versioni precedenti restano nelle [Releases](../../releases).

## Cosa serve

- un MSX turbo R: Panasonic FS-A1GT oppure FS-A1ST (bastano i 256 KB di serie)
- una scheda V9990 con 512 KB di memoria video, che disegna tutto: non serve sovrapporre l'immagine a quella dell'MSX
- una cartuccia flash da almeno 2 MB

Funziona anche su openMSX: le istruzioni sono nel file `LEGGIMI.txt`.

## Quale versione

| Versione | Per chi |
|---|---|
| **2 MB** | qualsiasi cartuccia flash da 2 MB o più con mapper ASCII8, Carnivore2 compresa |
| **4 MB** | MegaFlashROM SCC+ SD, cartucce con mapper NEO-8 come la MSX Pico+ (firmware 2.12 o più recente) e openMSX. Il paesaggio cambia due volte in ogni tappa |

## Come si avvia

> **La ROM di partenza è cambiata.** Ora serve quella con le tre canzoni classiche: la versione MSX2 del 1988 con la patch *Enhanced SMS BGM* di ToughkidCST (`OutRun_SMSBGMEnhanced_20240919.ips`). *Enhanced SMS 3D BGM*, usata prima, ha altre canzoni e non va bene.

1. Con [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) applica uno dei due file `.bps` alla tua copia di
   `Outrun - Sega (1988) [Enhanced SMS BGM].rom` (409600 byte, CRC32 `DE4514C0`)
2. Salva come `OUTRUN2M.ROM` (CRC32 `9E05710F`) oppure `OUTRUN4M.ROM` (CRC32 `E3BFE22D`)
3. Con la MegaFlashROM SCC+ SD: `SROM /E /D9 /R3 OUTRUN2M.ROM`. La 4 MB con SofaROM non parte, serve `OPFXSD OUTRUN4M.ROM /A8 /U`

La musica usa l'FM interno del turbo R. Per sentirla su una MoonSound (OPL4) tieni premuto il tasto O (la lettera) mentre scegli 1 o 2 nel menu, finché non parte la musica.

## Lo provi?

Compila `SCHEDA_PROVA.txt`, che trovi nello zip, oppure scrivi in [Issues](../../issues). Bastano due righe: se parte, se è fluido, se si sente la musica.

---

## English

A free, non-commercial, improved version of Out Run for MSX2 (1988). Landscapes, cars and the start have been redrawn for the V9990, and road and objects move at 60 frames per second.

> **This page contains the patch only.** The game ROM and the BIOS files are not included: please do not ask for them or share them here.

**[Download v1.9](https://github.com/Z80Nomad/outrun-turbor-v9990/raw/main/OutRun_V9990_v1.9_patch.zip)** (`OutRun_V9990_v1.9_patch.zip`)

**New in v1.9:** the songs are now the right ones: Magical Sound Shower, Passing Breeze and Splash Wave. The titles were these before, but two songs out of three were different ones. The screen no longer stays blue after the title from the second game on. Collisions with other cars have been revised, and some faults in the sky of the first stage are gone. Earlier versions are still in the [Releases](../../releases).

**You need**

- an MSX turbo R: Panasonic FS-A1GT or FS-A1ST (its 256 KB are enough)
- a V9990 card with 512 KB of video memory, which draws everything: no superimposing needed
- a flash cartridge of 2 MB or more

It also runs on openMSX: see `README.txt`.

**Which version:** 2 MB for any flash cartridge with ASCII8 mapper, Carnivore2 included. 4 MB for the MegaFlashROM SCC+ SD, for cartridges with the NEO-8 mapper such as the MSX Pico+ (firmware 2.12 or later, not tested on the real thing yet) and for openMSX, with a landscape that changes twice in every stage.

**How to start**

> **The base ROM has changed.** You now need the one with the three classic songs: the 1988 MSX2 version with the *Enhanced SMS BGM* patch by ToughkidCST (`OutRun_SMSBGMEnhanced_20240919.ips`). *Enhanced SMS 3D BGM*, used before, has other songs and will not work.

1. Use [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) to apply one of the two `.bps` files to your own copy of
   `Outrun - Sega (1988) [Enhanced SMS BGM].rom` (409600 bytes, CRC32 `DE4514C0`)
2. Save it as `OUTRUN2M.ROM` (CRC32 `9E05710F`) or `OUTRUN4M.ROM` (CRC32 `E3BFE22D`)
3. With the MegaFlashROM SCC+ SD: `SROM /E /D9 /R3 OUTRUN2M.ROM`. The 4 MB version does not start from SofaROM: use `OPFXSD OUTRUN4M.ROM /A8 /U`

The music uses the internal FM of the turbo R. To hear it on a MoonSound (OPL4), hold the letter O while you choose 1 or 2 in the menu, until the music starts.

**Trying it?** Fill in `SCHEDA_PROVA.txt` from the zip, or write in [Issues](../../issues). Two lines are enough: does it start, is it smooth, can you hear the music.

---

## Crediti / Credits

- Gioco originale / original game: Out Run, Sega / Pony Canyon (1988)
- Versione migliorata / enhanced version: Livio, con l'aiuto di Claude (AI) / with the help of Claude (AI)
- Musica FM / FM music: "Enhanced SMS BGM", ToughkidCST (2024)
- Intonazione MoonSound / MoonSound tuning: Clemens Ladisch (BSD)

Out Run è un marchio di Sega. Progetto amatoriale, non affiliato a Sega.
Out Run is a trademark of Sega. Fan project, not affiliated with Sega.
