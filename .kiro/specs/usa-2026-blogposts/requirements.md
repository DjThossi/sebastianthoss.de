# Requirements: Blogposts "USA 2026"

## 1. Ziel
Die Reisetagebuch-Datei `_scripts/PostGenerator/usa-2026.txt` wird in einzelne Blogposts zerlegt. Die Posts liegen zunächst im nicht öffentlichen Ordner `source/_familie/`. Fotos liefert der Nutzer später nach. Nach dem Fototausch entstehen die englischen Posts direkt im Zielordner, ohne Umweg über `_familie`.

## 2. Ist-Zustand

### Workflow
- Posts entstehen in `source/_familie/` mit `sitemap: false` und Layout `blog/de/familie`. Die Seite `/familie/` listet sie.
- `make scripts-move-blog-posts` (`_scripts/MoveBlogPosts/moveFamilieBlogEntry.php`) verschiebt jeweils den ältesten Post nach `source/_reiseblog/`:
  - Layout wird `blog/de/travel-blog`, `sitemap: true`, `headline_type: no`.
  - Die Trip-Kategorie (`$targetCategory`) wird ergänzt.
  - Es prüft, ob der Post unter `docs/familie` gebaut wurde, und gibt Titel und Link für Social Media aus.
  - Die Veröffentlichung lief bisher etwa alle 1 bis 3 Tage, jeweils mit Commit "Move familie blog post".
- Ein neuer Trip braucht zusätzlich:
  - Menüeintrag in `source/_layouts/german.html.twig` und `english.html.twig`
  - `source/de/reiseblog/<trip>/index.html` und `fotos.html.twig`
  - Einträge in `source/sitemap.xml.twig`
  - Bild-CSV `source/_includes/imageData/<trip>.csv` über den ImageGenerator
- Die englische Fassung erzeugt `_scripts/translateReiseblogToTravelblog.php` per Google Translate nach `source/_travelblog/`. Die Trip-Seiten liegen unter `source/en/travelblog/<trip>/`.

### Generator und Quelle
- `_scripts/PostGenerator/run.php` erzeugt aus `text.txt` genau einen Post. Das Datum muss als `DD.MM.YYYY Titel` vorliegen. Bei Daten ohne Jahr nimmt er fest 2024 an.
- Das Template `_scripts/PostGenerator/templates/_familie.html.twig` ist noch auf Sizilien eingestellt (Orte, Headline `mount-etna.jpg`, Bild `IMG_7212.jpg`).
- `usa-2026.txt` hat ca. 11.000 Wörter und deckt 11.09. bis 03.10.2026 ab. Die Tagesüberschriften haben verschiedene Formate (`11.09.2026 ...`, `12.09 ...`, `16.09. ...`, `22.09` ohne Titel). Am Ende steht eine Reisebilanz ("24 Tage Reisen ...").
- Das Verzeichnis `source/_familie/` existiert aktuell nicht.

### Erkenntnisse aus der Git-Historie (Dez. 2023 bis Feb. 2026 und danach)
- **Posts entstehen als Block in `_familie`, oft nachträglich.** Die Alpen-Posts von 2021 entstanden im März/April 2025 (Commits wie "Post 04.07.2021"), Istanbul/Dubai (Sep. 2024) im April/Mai 2025. Die USA-Posts 2025 liefen vom 19.05. bis 22.06., Südostasien vom 11.01. bis 08.03.2026, Sizilien am 21.–30.06.2026.
- **Ein Commit pro Post.** Die Commit-Nachricht ist der Titel (`DD.MM.YYYY Titel`). Danach folgen Nachkorrekturen mit "text corrections", "correction", "foto change" oder "spelling". Auch Fotos wurden erst nachträglich getauscht.
- **Veröffentlichung gestaffelt.** Das Move-Script verschiebt meist einen Post alle 1–3 Tage ("Move familie blog post"). Bei Alpen und Teneriffa waren es zeitweise mehrere pro Tag. Beispiele: USA 2025 vom 28.07. bis 03.10., Südostasien vom 17.03. bis 26.04., Sizilien vom 30.06. bis 17.08.
- **Prolog und Epilog sind üblich.** Beispiele: "USA Prolog", "USA Epilog", "Prolog/Epilog Südostasien", "Resümee Istanbul & Dubai". Der Prolog liegt meist am Starttag oder davor. Ein Prolog fehlt bei USA 2026, weil die Quelle keinen Text dafür hat.
- **Trip-Einführung.** Beim ersten Post eines neuen Trips wurde `_familie` umgebaut ("Umbau familie für 2025-usa und Post ... USA Prolog"), und die Trip-Seiten kamen beim Verschieben des ersten Posts dazu ("Introduce Teneriffa Blogs", "introduce 2025-vietnam-bali vacation").
- **Mehrere Tage in einem Post** sind üblich ("04 & 05.05.", "06. & 07.05.", "12. – 14.01."). Zwei Posts an einem Tag sind möglich, die Dateien bekommen dann ein Suffix (`2025-05-16-1-...`).
- **Englisch.** Die englische Fassung kam jeweils auf einmal und direkt in `_travelblog` ("introduce 2025-vietnam-bali in english", "Sizilien auf Englisch" am 30.06.2026). Das ist derselbe Weg wie in R7.

### Stil der bestehenden Reiseposts
- Wir-Form, Autorin Steffi, lockerer und humorvoller Ton mit Running Gags.
- Titel im Format `DD.MM.YYYY Slogan`.
- Ein Post hat ein Headline-Bild, ein Bild neben dem Text (`col-md-6`) und ein bis zwei weitere Bilder. Dazwischen stehen volle Textblöcke (`col-md-12`).
- Das Intro (ca. 150 Zeichen) im Frontmatter dient als Teaser in der Übersicht.

## 3. Funktionale Anforderungen

### R1: Schnitt der Quelldatei
- **R1.1** Die Quelle wurde am 26.12.2026 neu eingelesen. Sie hat ca. 11.450 Wörter und 23 Reisetage (11.09. bis 03.10.) mit je einer Überschrift (16.09. "Ausflug nach Atwater und Turlock" ergänzt). Es entsteht ein Post pro Tag, also 23 Posts, ohne Zusammenlegungen.
- **R1.2** Der Rückreisetag 03.10. und die Reisebilanz bilden gemeinsam den letzten Post (Epilog). Der 11.09. (ca. 1.180 Wörter) bleibt ein langer Post.
- **R1.3** Datum und Titel werden aus den uneinheitlichen Überschriften normalisiert. Das Jahr ist immer 2026.
- **R1.4** Titel haben das Format `DD.MM.YYYY Titel`. Die Titel der Quelle werden übernommen und nur gekürzt oder umformuliert, wenn sie zu lang sind. Für den 22.09. lautet der Titel "Lecker Apfelsaft". Die Postliste (Datum, Titel, Zusammenlegungen) gibt der Nutzer vor der Erzeugung frei.
- **R1.5** Es gibt keinen Intro-Post, weil die Quelle keinen Intro-Text enthält. Es wird kein Inhalt erfunden.

### R2: Textbearbeitung
- **R2.1** Erlaubt sind Korrekturen von Rechtschreibung, Zeichensetzung und Grammatik, das Aufteilen langer Absätze und leichtes Straffen für den Lesefluss. Pointen bleiben erhalten.
- **R2.2** Verboten sind komplette Umbauten und erfundene Inhalte. Fakten, Namen, Zahlen und Reihenfolge bleiben unverändert.
- **R2.3** Ton: Wir-Form, wie bei den bestehenden Reiseposts. Die Abschnitte vom 16.09. und 30.09. sind in Bastis Stil geschrieben ("Steffi und ich", Smileys). Der Text bleibt dort in der Ich-Perspektive.
- **R2.4** Die Zwischenstände des Hinflugs am 11.09. bleiben als Tagebuchform erhalten und werden nur gestrafft.
- **R2.5** Namen und persönliche Stellen (z. B. Chris' OP, Übelkeit auf der Küstenstraße) bleiben wie geschrieben (vom Nutzer bestätigt).
- **R2.6** Die Originaldatei `usa-2026.txt` bleibt unverändert.

### R3: Posts in `source/_familie/`
- **R3.1** Pfad: `source/_familie/YYYY-MM-DD-<slug>.html.twig`. Der Slug folgt den Ersetzungsregeln des PostGenerators (ä zu ae, & zu und usw.).
- **R3.2** Frontmatter:
  - `layout: blog/de/familie`, `sitemap: false`, `active_nav: travel-blog`
  - `categories: de, Reiseblog`
  - `locations`: die Städte und Orte, an denen die Reisenden an dem Tag waren, plus nur der Bundesstaat des Tages. Bei einem Grenzübertritt (23.09., Kalifornien nach Oregon) stehen beide. Die Posts am Anfang (11.09.) und am Ende (03.10.) nennen alle drei Bundesstaaten (Kalifornien, Oregon, Washington). Beispiel 14.09.: `Fresno, Sequoia National Park, Kalifornien`.
  - `author: Steffi`, außer bei den Posts 16.09. und 30.09. Dort entfällt der Eintrag, und das Layout (`blog/snippet/headline.html.twig`) zeigt automatisch "Sebastian Thoß".
  - `pagination` previous und next
  - `overview.intro` (Teaser, ca. 150 Zeichen)
- **R3.3** Die Trip-Kategorie `2026-usa` ergänzt das Move-Script erst beim Verschieben. Sie steht nicht schon in `_familie`.
- **R3.5** Kacheln in der Übersicht (`/familie/`, später `/de/reiseblog/2026-usa/`) sind alle gleich hoch (gemessen bei 1280 px Breite: 461 px):
  - Titel inklusive Datum passt in eine Zeile (ca. 34 Zeichen, bei breiten Buchstaben weniger).
  - Der Teaser (`overview.intro`) füllt drei Zeilen. Ist der erste Absatz kürzer als ca. 135 Zeichen, läuft der Teaser in den zweiten Absatz weiter, und der Post nutzt `overview.intro` nicht im Text.
  - Die ersten drei `locations` (nur sie zeigt die Übersicht) sind zusammen höchstens 32 Zeichen lang, sonst bricht die Zeile um. Der Bundesstaat steht zuerst. Weitere Orte folgen danach und erscheinen nur im Post-Kopf.
- **R3.4** Das Template `_familie.html.twig` wird auf USA umgestellt (Orte, Headline-Bild, Overview-Bild, Platzhalter-`alt`-Texte).

### R4: Platzhalter-Bilder
- **R4.1** Vorhanden sind drei Beispielbilder in `source/assets/img/blog/2026-usa/`: `golden-gate-bridge.jpg` (Panorama, Headline), `DSC02810.jpg` (Querformat) und `DSC02881.jpg` (Hochformat). Es sind die ersten Bilder der Reise und bleiben dauerhaft vorhanden, auch in der Foto-CSV.
- **R4.5** Die Posts kommen ohne Hochformat-Bilder aus (Wunsch des Nutzers). Alle Inline-Bilder sind Querformat. Das Hochformat `DSC02881.jpg` wird in keinem Post verwendet. Ob es später aus Ordner und CSV entfernt wird, entscheidet der Nutzer.
- **R4.2** Beide Bilder werden mit dem ImageGenerator erzeugt und liegen danach in `source/assets/img/blog/2026-usa/` (große Variante, 1024 px lange Seite) und `.../small/` (455 px).
- **R4.4** [x] Der ImageGenerator (`_scripts/ImageGenerator/run.php`) wird für `2026-usa` umgebaut:
  - `$folderFileName` steht auf `2026-usa` (bisher `2026-sicily`). Die Flags `$generateBothImages = true` und `$generatePanoramaOnly = false` bleiben, `$imageGenerationOnly` und `$generateProd` bleiben `false`.
  - Die Eingabe liegt in `_scripts/ImageGenerator/input/`. Das Script legt Zielordner und `small/` an, verschiebt die Bilder und löscht die Eingabedateien.
  - Es schreibt `_scripts/ImageGenerator/data/existing-images-2026-usa.php` und `source/_includes/imageData/2026-usa.csv` neu. Die CSV speist die Fotoseite des Trips.
  - Der Lauf erfolgt mit `make scripts-image-generator` (Docker, ImageMagick).
  - Nur diese Konfiguration ändert sich. Die Logik des Scripts bleibt unangetastet (N2).
  - Die beiden Platzhalter-Bilder landen automatisch in der Foto-CSV. Beim späteren Fototausch werden sie dort ersetzt oder entfernt (siehe offene Punkte).
- **R4.3** Alle Posts nutzen zunächst dasselbe Headline-Bild `golden-gate-bridge.jpg` und das Querformat `DSC02810.jpg` (`small/DSC02810.jpg`) für alle Inline-Bilder. Der Nutzer tauscht sie später pro Post. Bildpfade und `alt`-Texte sind pro Post leicht auffindbar.

### R5: Layout und Abstände
- **R5.1** Die Struktur folgt den Mustern `col-md-6` (Text neben Bild), `md-6-left` und `md-12`.
- **R5.2** Über und unter den Bildern entstehen keine großen oder zu engen Lücken zum Text. Die Textmenge pro Abschnitt passt zur Höhe des Querformat-Bildes.
- **R5.3** Prüfung im Browser unter `http://localhost:8081/familie/` nach `make generate-dev`, bei Desktop- und Mobilbreite. Auffälligkeiten werden vor der Übergabe behoben.

### R6: Trip-Einführung
- **R6.1** Menüpunkt (de), `source/de/reiseblog/2026-usa/index.html`, `fotos.html.twig`, Sitemap-Einträge und `$targetCategory` im Move-Script werden erst vorbereitet, wenn alle Familie-Posts fertig sind und der erste Post verschoben wird (wie bei früheren Trips).
- **R6.2** Trip-Kategorie, Bildordner und Seitenordner heißen `2026-usa` (`2025-usa` ist der Trip New York & Florida und bleibt unberührt). Menütitel "2026 USA" (de und en, vom Nutzer bestätigt).

### R7: Englische Fassung
- **R7.1** Sie startet erst, nachdem der Nutzer die Fotos ausgetauscht hat.
- **R7.2** Die englischen Posts entstehen direkt in `source/_travelblog/` (Layout `blog/en/travelblog`, Kategorien `en`, `travelblog`, Trip-Kategorie, `sitemap: true`, `headline_type: no`), ohne Umweg über `_familie`.
- **R7.3** Die Übersetzung verarbeitet nur die neuen USA-Posts. Sie nutzt das bestehende Script oder eine kleine Anpassung davon.
- **R7.4** Ergänzt werden `source/en/travelblog/<trip>/index.html` und `photos.html.twig`, der englische Menüpunkt ("2026 USA") und die Sitemap.
- **R7.5** Der Nutzer prüft die englischen Texte stichprobenartig (Pointen, Eigennamen, Maßeinheiten) vor dem Commit.

## 4. Nicht-funktionale Anforderungen
- **N1** Prod-Generierung (`docs/`) und Commits macht der Nutzer oder erst auf ausdrücklichen Auftrag.
- **N2** Keine unaufgeforderten Refactorings an Generator, Layouts oder bestehenden Posts.
- **N3** Trip-Parameter (Kategorie, Bildordner, Orte) stehen gebündelt am Dateianfang bzw. im Template, damit sie für spätere Trips wiederverwendbar sind.

## 5. Abnahmekriterien
1. Eine freigegebene Postliste mit Datum, Titel und Zusammenlegungen liegt vor.
2. Alle Posts liegen in `source/_familie/`, haben gültiges Frontmatter und erscheinen unter `/familie/`.
3. Jeder Text entspricht der Quelle bis auf erlaubte Korrekturen (R2).
4. Headline- und Inline-Bilder sind angelegt und im Browser sichtbar.
5. Die Abstände rund um die Bilder sind unauffällig (R5.2), bei Desktop und Mobil.
6. Das Move-Script verschiebt einen Post korrekt in die Trip-Kategorie.
7. Nach dem Fototausch entstehen die englischen Posts direkt in `_travelblog` und sind unter `/en/travelblog/...` abrufbar.

## 6. Offene Punkte
Entschieden (26.12.2026): Titel dürfen gekürzt werden, 22.09. heißt "Lecker Apfelsaft", 16.09. hat eine eigene Überschrift, 23 Posts ohne Zusammenlegung, 11.09. bleibt ein langer Post, Autor entfällt bei 16.09. und 30.09. (Standard "Sebastian Thoß"), Locations enthalten Städte und aktuellen Bundesstaat (11.09. und 03.10.: alle drei), Namen und persönliche Stellen bleiben, Trip-Einführung und Sitemap erst beim ersten Verschieben, Beispielbilder bleiben in der CSV, keine Hochformat-Bilder, Menütitel "2026 USA".

Offen: keine. Die Postliste (Datum, Titel) wird vor der Erzeugung noch zur Freigabe vorgelegt (R1.4).
