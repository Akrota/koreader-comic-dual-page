<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Comic Dual Page for KOReader

**Two comic pages side by side in landscape.**<br>
Double-page spreads are detected and shown on their own.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-comic-dual-page?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-comic-dual-page/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-AGPL--3.0-8b949e)

<a href="https://github.com/Akrota/koreader-comic-dual-page/releases/latest/download/comicdualpage.koplugin.zip"><img src="docs/download.svg" height="46" alt="Download the ZIP"></a>

[**Install**](#install) · [**Report a problem**](../../issues) · [**Deutsch**](README.de.md)

</div>

---

> **Based on [ComicReader](https://github.com/KORComic/comicreader.koplugin) 0.0.7 by [KORComic](https://github.com/KORComic)** (AGPL-3.0).
> The dual page mode and almost all of the code come from the original. This is an unofficial version that adds spread detection and a few fixes. All credit for the original plugin goes to its authors. If you like it, please star the original too.
> The idea for the spread detection comes from [pull request #78](https://github.com/KORComic/comicreader.koplugin/pull/78) by hatlessman. It was implemented anew for version 0.0.7.

## What it does

- **Two pages at once.** Rotate the e-reader to landscape and read like in a printed comic.
- **Spreads are detected.** Landscape pages stand on their own, and the pages around them are paired anew so nothing shifts.
- **Cover and manga.** First page as cover, right to left, and automatic start on rotating.
- **Per comic.** The detection can be switched off for each comic.
- **English and German:** the plugin follows KOReader's language.

<div align="center">

<table>
<tr><td align="center" valign="top" width="50%"><img src="docs/screenshots/menu.png" width="260" alt="Dual Page menu: detect spreads, first page is cover, right to left, auto enable"><br><sub>Dual Page menu: detect spreads, first page is cover, right to left, auto enable</sub></td><td align="center" valign="top" width="50%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Help text for dual page mode"><br><sub>Help text for dual page mode</sub></td></tr>
</table>

</div>

<details>
<summary><b>New: spread detection</b></summary>

Pages in landscape format (wider than tall) count as spreads and are shown **on their own**. The pages before and after are re-paired so that nothing shifts:

- Portrait + portrait = pair
- Landscape = on its own
- Portrait directly before a landscape page = on its own
- Cover (if "First page is cover" is on) = on its own

Example with spreads on pages 3 and 6: views 1+2 · 3 · 4+5 · 6 · 7+8.

This applies to page turning, jumping, bookmarks and the dog-ear. When a page stands alone, the bookmark no longer asks "left or right page".

**Setting:** open a comic, then go to: top menu → "Dual Page Mode" → **Detect spreads**. The settings there can also be changed in portrait, before you rotate. It is on by default and can be switched off per comic. When it is off, everything behaves exactly like the original.

**Speed:** For the detection, the size of every page must be known. The first time a comic is opened in dual page mode, the pages up to the current page are measured once, and while you read on, the next ones are measured. The result is saved with the comic, so after that there's no waiting.

</details>

## Install

1. [**Download the ZIP**](https://github.com/Akrota/koreader-comic-dual-page/releases/latest/download/comicdualpage.koplugin.zip) and unpack it. Older versions are under [Releases](../../releases).
2. **Delete the original `comicreader.koplugin`** from KOReader's `plugins` folder. Both change the same parts of KOReader and must not be installed at the same time.
3. Copy the folder **`comicdualpage.koplugin`** to KOReader's `plugins` folder. On a Kobo, that is `.adds/koreader/plugins/`.
4. Restart KOReader.

ZenOS users: don't reinstall the original from the ZenOS storefront.

<details>
<summary><b>Statistics</b></summary>

As with the original: without the adapted statistics plugin from the original project, KOReader's reading statistics count a dual view as one page in dual page mode. Everything else works independently of that.

</details>

<details>
<summary><b>Changes from the original (AGPL notice)</b></summary>

Changed by Claude (AI by Anthropic) in October 2026:

- The folder, plugin name and module path are renamed (`crplus/` instead of `src/`), so it never collides with the original.
- `crplus/readerpaging.lua`: the spread detection is added at the end of the file (page pairing, page turning, the bookmark question and the menu entry). The original functions stay unchanged and are used when the detection is off.
- Name "Comic Dual Page" (`comicdualpage.koplugin`) and `_meta.lua` with a bilingual description.
- Fixes: the last page is always reached when turning pages in dual page mode (original issue #76); books with flowing text (EPUB) are no longer affected (#65); the settings in the dual page menu can also be changed in portrait; a "How does it work?" entry at the end of that menu.

The full source code is in this repository, under the same license as the original.

</details>

## More KOReader plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh against ghosting, dark borders and a clock for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tone curve for comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-by-panel view (fork of JorgeTheFox's plugin)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Convert comics, PDF and EPUB to CBZ on the device</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic folders to series with volume numbers</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive as a cloud library</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoiler-free AI recap for books</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Guitar tabs and chords for e-ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>Keep Wi-Fi on while charging</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Gesture for the ZenOS page browser</td></tr>
</table>

## Tested on

Kobo Libra Colour with KOReader 2026.07.1 and ZenOS.

## Who made this

- **Original plugin:** [KORComic](https://github.com/KORComic) and the contributors of [comicreader.koplugin](https://github.com/KORComic/comicreader.koplugin).
- **Idea for the spread detection:** hatlessman ([pull request #78](https://github.com/KORComic/comicreader.koplugin/pull/78)).
- **Changes in this version:** written entirely by **Claude**, an AI by Anthropic (in Claude Code). The owner of this repository asked for the feature, tested on a Kobo and gave feedback, but did not write the code.

Please report problems with this version [here](../../issues), not to the original project. There is no warranty and no guaranteed support.

## License

[GNU AGPL-3.0](LICENSE.md), the same as the original.

---

<details>
<summary><b>Deutsche Beschreibung</b></summary>

> **Basiert auf [ComicReader](https://github.com/KORComic/comicreader.koplugin) 0.0.7 von [KORComic](https://github.com/KORComic)** (AGPL-3.0).
> Der Doppelseiten-Modus und fast der gesamte Code stammen vom Original. Dies ist eine inoffizielle Fassung, die eine Doppelseiten-Erkennung und ein paar Fehlerbehebungen ergänzt. Alle Credits für das Original-Plugin gehören seinen Autoren. Wenn es dir gefällt, gib bitte auch dem Original einen Stern.
> Die Idee für die Doppelseiten-Erkennung stammt aus [Pull Request #78](https://github.com/KORComic/comicreader.koplugin/pull/78) von hatlessman. Sie wurde für Version 0.0.7 neu umgesetzt.

ComicReader zeigt im Querformat zwei Comic-Seiten nebeneinander. Das Original paart dabei immer 1+2, 3+4 usw., auch wenn eine Seite schon selbst eine Doppelseite ist. Dann landen zwei Querformat-Seiten nebeneinander.

### Neu: Doppelseiten erkennen

Seiten im Querformat (breiter als hoch) gelten als Doppelseite und werden **allein** angezeigt. Die Seiten davor und danach werden passend neu gepaart, damit nichts verrutscht:

- Hochformat + Hochformat = Paar
- Querformat = allein
- Hochformat direkt vor einer Querformat-Seite = allein
- Cover (falls „First page is cover“ an ist) = allein

Beispiel mit Doppelseiten auf Seite 3 und 6: Ansichten 1+2 · 3 · 4+5 · 6 · 7+8.

Das gilt für Blättern, Springen, Lesezeichen und Eselsohr. Steht eine Seite allein, fragt das Lesezeichen nicht mehr „linke oder rechte Seite“.

**Einstellung:** Einen Comic öffnen, dann: oberes Menü → „Dual Page Mode“ → **Doppelseiten erkennen**. Die Einstellungen dort lassen sich auch im Hochformat ändern, schon vor dem Drehen. Standardmäßig an und pro Comic abschaltbar. Ausgeschaltet verhält sich alles genau wie im Original.

**Geschwindigkeit:** Für die Erkennung muss die Größe jeder Seite bekannt sein. Beim ersten Öffnen eines Comics im Doppelseiten-Modus werden die Seiten bis zur aktuellen Seite einmal vermessen, beim Weiterlesen jeweils die nächsten. Das Ergebnis wird im Comic gespeichert, danach gibt es keine Wartezeit mehr.

Die ausführliche deutsche Anleitung steht in der [README.de.md](README.de.md).

</details>
