# Out Run per turbo R + V9990

> [!WARNING]
> **SERVE UN MSX turbo R CON UNA SCHEDA V9990** (GFX9000, Powergraph, Neo9990...). È una **versione di prova**: le versioni precedenti sono già state provate su macchine vere, la v1.8 per ora solo su emulatore.<br><br>**YOU NEED AN MSX turbo R WITH A V9990 CARD** (GFX9000, Powergraph, Neo9990...). This is a **test version**: earlier versions have been tried on real machines, v1.8 only on emulator so far.

*(English below)*

Versione migliorata, amatoriale e gratuita, di Out Run per MSX2 (1988). Paesaggi, auto e partenza sono stati ridisegnati per la V9990, e strada e oggetti si muovono a 60 fotogrammi al secondo.

![Out Run per turbo R e V9990](schermata.png)

> **Qui trovi solo la patch.** La ROM del gioco e i BIOS non sono inclusi: per favore non chiederli e non condividerli qui.

## Scaricare

**[Scarica la v1.8](https://github.com/Z80Nomad/outrun-turbor-v9990/raw/main/OutRun_V9990_v1.8_patch.zip)** (`OutRun_V9990_v1.8_patch.zip`)

**Novità della v1.8:** cambia solo la versione da 4 MB. Con le cartucce che leggevano solo i primi 2 MB la grafica si corrompeva di colpo durante la gara; ora non succede più. La ROM inoltre segnala da sola il mapper NEO-8, che serve alla MSX Pico+. La 2 MB è uguale alla v1.7: se hai già quella, non devi rifare niente. Le versioni precedenti restano nelle [Releases](../../releases).

## Cosa serve

- un MSX turbo R: Panasonic FS-A1GT oppure FS-A1ST (bastano i 256 KB di serie)
- una scheda V9990 con 512 KB di memoria video, che disegna tutto: non serve sovrapporre l'immagine a quella dell'MSX
- una cartuccia flash da almeno 2 MB

Funziona anche su openMSX: le istruzioni sono nel file `LEGGIMI.txt`.

## Quale versione

| Versione | Per chi |
|---|---|
| **2 MB** | qualsiasi cartuccia flash da 2 MB o più con mapper ASCII8, Carnivore2 compresa |
| **4 MB** | MegaFlashROM SCC+ SD, cartucce con mapper NEO-8 come la MSX Pico+ (firmware 2.12 o più recente, ancora da provare dal vero) e openMSX. Il paesaggio cambia due volte in ogni tappa |

## Come si avvia

1. Con [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) applica uno dei due file `.bps` alla tua copia di
   `Outrun - Sega (1988) [Enhanced SMS 3D BGM].rom` (393216 byte, CRC32 `69CF61FB`)
2. Salva come `OUTRUN2M.ROM` (CRC32 `B0B7C3F4`) oppure `OUTRUN4M.ROM` (CRC32 `9764919F`)
3. Con la MegaFlashROM SCC+ SD: `OPFXSD OUTRUN2M.ROM /A8 /U`

La musica usa l'FM interno del turbo R. Per sentirla su una MoonSound (OPL4) tieni premuto il tasto O (la lettera) mentre scegli 1 o 2 nel menu, finché non parte la musica.

## Lo provi?

Compila `SCHEDA_PROVA.txt`, che trovi nello zip, oppure scrivi in [Issues](../../issues). Bastano due righe: se parte, se è fluido, se si sente la musica.

---

## English

A free, non-commercial, improved version of Out Run for MSX2 (1988). Landscapes, cars and the start have been redrawn for the V9990, and road and objects move at 60 frames per second.

> **This page contains the patch only.** The game ROM and the BIOS files are not included: please do not ask for them or share them here.

**[Download v1.8](https://github.com/Z80Nomad/outrun-turbor-v9990/raw/main/OutRun_V9990_v1.8_patch.zip)** (`OutRun_V9990_v1.8_patch.zip`)

**New in v1.8:** only the 4 MB version changes. On cartridges that could only read the first 2 MB, graphics suddenly got corrupted during the race; this no longer happens. The ROM also identifies itself as NEO-8, which the MSX Pico+ needs. The 2 MB one is the same as v1.7: if you already have it, there is nothing to redo. Earlier versions are still in the [Releases](../../releases).

**You need**

- an MSX turbo R: Panasonic FS-A1GT or FS-A1ST (its 256 KB are enough)
- a V9990 card with 512 KB of video memory, which draws everything: no superimposing needed
- a flash cartridge of 2 MB or more

It also runs on openMSX: see `README.txt`.

**Which version:** 2 MB for any flash cartridge with ASCII8 mapper, Carnivore2 included. 4 MB for the MegaFlashROM SCC+ SD, for cartridges with the NEO-8 mapper such as the MSX Pico+ (firmware 2.12 or later, not tested on the real thing yet) and for openMSX, with a landscape that changes twice in every stage.

**How to start**

1. Use [RomPatcher.js](https://www.marcrobledo.com/RomPatcher.js) to apply one of the two `.bps` files to your own copy of
   `Outrun - Sega (1988) [Enhanced SMS 3D BGM].rom` (393216 bytes, CRC32 `69CF61FB`)
2. Save it as `OUTRUN2M.ROM` (CRC32 `B0B7C3F4`) or `OUTRUN4M.ROM` (CRC32 `9764919F`)
3. With the MegaFlashROM SCC+ SD: `OPFXSD OUTRUN2M.ROM /A8 /U`

The music uses the internal FM of the turbo R. To hear it on a MoonSound (OPL4), hold the letter O while you choose 1 or 2 in the menu, until the music starts.

**Trying it?** Fill in `SCHEDA_PROVA.txt` from the zip, or write in [Issues](../../issues). Two lines are enough: does it start, is it smooth, can you hear the music.

---

## Crediti / Credits

- Gioco originale / original game: Out Run, Sega / Pony Canyon (1988)
- Versione migliorata / enhanced version: Livio, con l'aiuto di Claude (AI) / with the help of Claude (AI)
- Musica FM / FM music: "Enhanced SMS 3D BGM", ToughkidCST (2024)
- Intonazione MoonSound / MoonSound tuning: Clemens Ladisch (BSD)

Out Run è un marchio di Sega. Progetto amatoriale, non affiliato a Sega.
Out Run is a trademark of Sega. Fan project, not affiliated with Sega.
