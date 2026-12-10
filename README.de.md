<div align="center">

<img src="docs/icon.svg" width="112" alt="">

# Comic Dual Page für KOReader

**Zwei Comicseiten nebeneinander im Querformat.**<br>
Doppelseiten werden erkannt und einzeln gezeigt.

![KOReader plugin](https://img.shields.io/badge/KOReader-plugin-2f6f4f) ![Version](https://img.shields.io/github/v/release/Akrota/koreader-comic-dual-page?label=version&color=1f6feb) ![Downloads](https://img.shields.io/github/downloads/Akrota/koreader-comic-dual-page/total?label=downloads&color=2ea043) ![License](https://img.shields.io/badge/license-AGPL--3.0-8b949e)

<a href="https://github.com/Akrota/koreader-comic-dual-page/releases/latest/download/comicdualpage.koplugin.zip"><img src="docs/download-de.svg" height="46" alt="ZIP herunterladen"></a>

[**Installieren**](#installieren) · [**Problem melden**](../../issues) · [**English**](README.md)

</div>

---

> **Basiert auf [ComicReader](https://github.com/KORComic/comicreader.koplugin) 0.0.7 von [KORComic](https://github.com/KORComic)** (AGPL-3.0).
> Der Doppelseiten-Modus und fast der gesamte Code stammen vom Original. Dies ist eine inoffizielle Fassung, die eine Doppelseiten-Erkennung und ein paar Fehlerbehebungen ergänzt. Alle Credits für das Original-Plugin gehören seinen Autoren. Wenn es dir gefällt, gib bitte auch dem Original einen Stern.
> Die Idee für die Doppelseiten-Erkennung stammt aus [Pull Request #78](https://github.com/KORComic/comicreader.koplugin/pull/78) von hatlessman. Sie wurde für Version 0.0.7 neu umgesetzt.

## Was es macht

- **Zwei Seiten auf einmal.** E-Reader ins Querformat drehen und lesen wie im gedruckten Comic.
- **Doppelseiten werden erkannt.** Seiten im Querformat stehen allein, die Seiten davor und danach werden neu gepaart, damit nichts verrutscht.
- **Cover und Manga.** Erste Seite als Cover, von rechts nach links, automatisch beim Drehen.
- **Pro Comic.** Die Erkennung lässt sich für jeden Comic abschalten.
- **Deutsch und Englisch:** das Plugin richtet sich nach der Sprache von KOReader.

<div align="center">

<table>
<tr><td align="center" valign="top" width="50%"><img src="docs/screenshots/menu.png" width="260" alt="Dual-Page-Menü: Doppelseiten erkennen, erste Seite = Cover, rechts nach links, automatisch an"><br><sub>Dual-Page-Menü: Doppelseiten erkennen, erste Seite = Cover, rechts nach links, automatisch an</sub></td><td align="center" valign="top" width="50%"><img src="docs/screenshots/how-it-works.png" width="260" alt="Hilfetext zum Doppelseiten-Modus"><br><sub>Hilfetext zum Doppelseiten-Modus</sub></td></tr>
</table>

<sub>Die Bilder zeigen die englische Oberfläche. In einem deutschen KOReader sind die Texte deutsch.</sub>

</div>

<details>
<summary><b>Neu: Doppelseiten erkennen</b></summary>

Seiten im Querformat (breiter als hoch) gelten als Doppelseite und werden **allein** angezeigt. Die Seiten davor und danach werden passend neu gepaart, damit nichts verrutscht:

- Hochformat + Hochformat = Paar
- Querformat = allein
- Hochformat direkt vor einer Querformat-Seite = allein
- Cover (falls „First page is cover“ an ist) = allein

Beispiel mit Doppelseiten auf Seite 3 und 6: Ansichten 1+2 · 3 · 4+5 · 6 · 7+8.

Das gilt für Blättern, Springen, Lesezeichen und Eselsohr. Steht eine Seite allein, fragt das Lesezeichen nicht mehr „linke oder rechte Seite“.

**Einstellung:** Einen Comic öffnen, dann: oberes Menü → „Dual Page Mode“ → **Doppelseiten erkennen**. Die Einstellungen dort lassen sich auch im Hochformat ändern, schon vor dem Drehen. Standardmäßig an und pro Comic abschaltbar. Ausgeschaltet verhält sich alles genau wie im Original.

**Geschwindigkeit:** Für die Erkennung muss die Größe jeder Seite bekannt sein. Beim ersten Öffnen eines Comics im Doppelseiten-Modus werden die Seiten bis zur aktuellen Seite einmal vermessen, beim Weiterlesen jeweils die nächsten. Das Ergebnis wird im Comic gespeichert, danach gibt es keine Wartezeit mehr.

</details>

## Installieren

1. [**ZIP herunterladen**](https://github.com/Akrota/koreader-comic-dual-page/releases/latest/download/comicdualpage.koplugin.zip) und entpacken. Ältere Versionen stehen unter [Releases](../../releases).
2. Das Original **`comicreader.koplugin` aus dem `plugins`-Ordner löschen**. Beide verändern dieselben Teile von KOReader und dürfen nicht gleichzeitig installiert sein.
3. Den Ordner **`comicdualpage.koplugin`** in KOReaders `plugins`-Ordner kopieren. Auf dem Kobo ist das `.adds/koreader/plugins/`.
4. KOReader neu starten.

Mit ZenOS: Das Original nicht über die ZenOS-Storefront wieder installieren.

<details>
<summary><b>Statistik</b></summary>

Wie beim Original: Ohne das angepasste Statistik-Plugin aus dem Original-Projekt zählt KOReaders Lesestatistik im Doppelseiten-Modus eine Doppelansicht als eine Seite. Alles andere funktioniert unabhängig davon.

</details>

<details>
<summary><b>Änderungen gegenüber dem Original (AGPL-Hinweis)</b></summary>

Geändert von Claude (KI von Anthropic) im Oktober 2026:

- Ordner, Plugin-Name und Modulpfad sind umbenannt (`crplus/` statt `src/`), damit es nie mit dem Original kollidiert.
- `crplus/readerpaging.lua`: Die Doppelseiten-Erkennung ist am Dateiende ergänzt (Seitenaufteilung, Blättern, Lesezeichen-Abfrage, Menüpunkt). Die Original-Funktionen bleiben unverändert und werden bei ausgeschalteter Erkennung genutzt.
- Name „Comic Dual Page“ (`comicdualpage.koplugin`) und `_meta.lua` mit zweisprachiger Beschreibung.
- Fehlerbehebungen: Im Doppelseiten-Modus wird beim Blättern immer die letzte Seite erreicht (Original-Issue #76). Bücher mit fließendem Text (EPUB) sind nicht mehr betroffen (#65). Die Einstellungen im Doppelseiten-Menü lassen sich auch im Hochformat ändern. Am Ende des Menüs steht „Wie funktioniert das?“.

Der vollständige Quellcode liegt in diesem Projekt, unter derselben Lizenz wie das Original.

</details>

## Weitere KOReader-Plugins

<table>
<tr><td><a href="https://github.com/Akrota/koreader-comic-display"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-display/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-display"><b>Comic Display</b></a><br>Refresh gegen Ghosting, dunkle Ränder und Uhr für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-levels"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-levels/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-levels"><b>Levels / Tonwerte</b></a><br>Tonwertkurve für Comics</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><img src="https://raw.githubusercontent.com/Akrota/koreader-comic-panel-zoom/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-comic-panel-zoom"><b>Comic Panel Zoom</b></a><br>Panel-für-Panel-Ansicht (Fork von JorgeTheFox)</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-cbz-converter"><img src="https://raw.githubusercontent.com/Akrota/koreader-cbz-converter/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-cbz-converter"><b>CBZ Converter</b></a><br>Comics, PDF und EPUB auf dem Gerät in CBZ umwandeln</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-folder-to-series"><img src="https://raw.githubusercontent.com/Akrota/koreader-folder-to-series/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-folder-to-series"><b>Folder to series</b></a><br>Comic-Ordner zu Reihen mit Bandnummern</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-drive-library"><img src="https://raw.githubusercontent.com/Akrota/koreader-drive-library/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-drive-library"><b>Drive Library</b></a><br>Google Drive als Cloud-Bibliothek</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-story-recall"><img src="https://raw.githubusercontent.com/Akrota/koreader-story-recall/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-story-recall"><b>Story Recall</b></a><br>Spoilerfreier KI-Rückblick auf Bücher</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><img src="https://raw.githubusercontent.com/Akrota/koreader-guitar-tab-reader/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-guitar-tab-reader"><b>Guitar Tab Reader</b></a><br>Gitarren-Tabs und Chords für E-Ink</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><img src="https://raw.githubusercontent.com/Akrota/koreader-wifi-while-charging/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-wifi-while-charging"><b>Wi-Fi while charging</b></a><br>WLAN anlassen, solange das Gerät lädt</td></tr>
<tr><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><img src="https://raw.githubusercontent.com/Akrota/koreader-zen-page-browser-gesture/main/docs/icon.svg" width="40" alt=""></a></td><td><a href="https://github.com/Akrota/koreader-zen-page-browser-gesture"><b>Zen page browser gesture</b></a><br>Geste für den ZenOS-Seitenbrowser</td></tr>
</table>

## Getestet auf

Kobo Libra Colour mit KOReader 2026.07.1 und ZenOS.

## Wer das gemacht hat

- **Original-Plugin:** [KORComic](https://github.com/KORComic) und die Mitwirkenden von [comicreader.koplugin](https://github.com/KORComic/comicreader.koplugin).
- **Idee für die Doppelseiten-Erkennung:** hatlessman ([Pull Request #78](https://github.com/KORComic/comicreader.koplugin/pull/78)).
- **Änderungen in dieser Fassung:** vollständig von **Claude** geschrieben, einer KI von Anthropic (in Claude Code). Der Inhaber dieses Projekts hat sich die Funktion gewünscht, auf dem Kobo getestet und Rückmeldungen gegeben, aber keinen Code geschrieben.

Probleme mit dieser Fassung bitte [hier](../../issues) melden, nicht beim Original-Projekt. Es gibt keine Garantie und keinen festen Support.

## Lizenz

[GNU AGPL-3.0](LICENSE.md), wie das Original.
