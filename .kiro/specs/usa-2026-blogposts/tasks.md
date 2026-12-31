# Tasks: Blogposts "USA 2026"

Die Arbeit läuft in vier Etappen. Jede Etappe endet mit einem Ergebnis, das der Nutzer abnimmt, bevor die nächste beginnt. Die Anforderungen (R1 bis R7) stehen in `requirements.md`.

## Etappe 0: Vorbereitung (erledigt)
- [x] ImageGenerator auf `2026-usa` umgebaut (R4.4).
- [x] Beispielbilder erzeugt: `golden-gate-bridge.jpg`, `DSC02810.jpg`, `DSC02881.jpg` (R4.1).
- [x] Postliste mit 23 Posts abgestimmt (R1).

## Etappe 1: Kiro erzeugt die Posts in `_familie`
Verantwortlich: Kiro. Kein Commit, kein Prod-Build.

- [x] 1.1 Das Template `_scripts/PostGenerator/templates/_familie.html.twig` auf USA umstellen (R3.4):
  - Headline `/assets/img/blog/2026-usa/golden-gate-bridge.jpg`
  - Overview-Bild `/assets/img/blog/2026-usa/small/DSC02810.jpg`
  - `locations` pro Post (Städte und aktueller Bundesstaat, R3.2)
  - Platzhalter-`alt`-Texte, die der Nutzer leicht findet
- [x] 1.2 Die 23 Posts aus `usa-2026.txt` als `source/_familie/2026-MM-DD-<slug>.html.twig` erzeugen (R1, R2, R3). Dabei:
  - Rechtschreibung und Lesefluss korrigieren, nichts erfinden oder umbauen (R2).
  - Teaser-Intro (ca. 150 Zeichen) pro Post setzen.
  - Autor `Steffi`, bei 16.09. und 30.09. ohne `author` (R3.2).
  - Nur Querformat-Bilder (`DSC02810.jpg`) als Inline-Bilder, nach den Mustern `col-md-6`, `md-6-left` und `md-12` (R4.5, R5.1).
- [x] 1.3 Layout im Browser prüfen: `make generate-dev`, dann `http://localhost:8081/familie/` und jeden Post. Desktop und Mobil. Keine großen oder zu engen Lücken über und unter Bildern (R5.2, R5.3). Auffälligkeiten sofort beheben.
- [x] 1.4 Gegenprobe: Textabgleich mit der Quelle (Zahlen, Namen, Reihenfolge) und Kontrolle der Frontmatter-Felder.

Ergebnis: 23 Posts unter `/familie/`, lokal gebaut, nicht committet. Kiro meldet fertig und nennt Auffälligkeiten.

## Etappe 2: Nutzer setzt Bilder ein und prüft die Texte
Verantwortlich: Nutzer. Kiro hilft nur auf Zuruf.

- [x] 2.1 Eigene Fotos mit `make scripts-image-generator` erzeugen. Dabei legt der Generator sie in `source/assets/img/blog/2026-usa/` und `.../small/` ab und ergänzt `2026-usa.csv`.
- [x] 2.2 In jedem Post das Overview-Bild und die weiteren Bilder austauschen und die `alt`-Texte ausfüllen. Das Headline-Bild je Post ersetzen.
- [x] 2.3 Alle Texte lesen und korrigieren. Stellen, die du ändern willst, kannst du Kiro nennen.
- [x] 2.4 Bei Bedarf Kiro rufen: Bild-Abstände nachziehen, Texte kürzen oder teilen, Zusammenlegungen ändern.
- [x] 2.5 Browser-Check der fertigen Posts unter `/familie/`.

Ergebnis: Alle Posts in `_familie` sind inhaltlich und bildlich fertig.

## Etappe 3: Commit und erster Umzug mit Trip-Einführung
Verantwortlich: Kiro und Nutzer gemeinsam. Commits nur nach ausdrücklichem Auftrag (N1).

- [x] 3.1 Alles committen, was zu den fertigen Familie-Posts gehört (Posts, Bilder, CSV, Template). Commit-Nachricht nach Muster der Historie, z. B. "USA 2026".
- [x] 3.2 Trip-Einführung vorbereiten (R6.1):
  - `$targetCategory = '2026-usa'` im Move-Script `_scripts/MoveBlogPosts/moveFamilieBlogEntry.php`.
  - Menüpunkt "2026 USA" in `source/_layouts/german.html.twig`.
  - `source/de/reiseblog/2026-usa/index.html` und `fotos.html.twig` (nach Vorlage `2026-sizilien`).
  - Einträge in `source/sitemap.xml.twig`.
- [x] 3.3 Den ersten Post verschieben: `make scripts-move-blog-posts` (der Aufruf von `takeItLive.sh` in `run.sh` ist derzeit auskommentiert, der Nutzer entscheidet, ob er ihn nutzt).
- [x] 3.4 Prod bauen (`make generate-prod`) und prüfen:
  - Der Post erscheint unter `/de/reiseblog/2026/09/11/...`.
  - Die Übersicht `/de/reiseblog/2026-usa/`, das Menü und die Fotoseite funktionieren.
  - Die Sitemap enthält die neuen Einträge.
  - Die übrigen 22 Posts bleiben unter `/familie/`.
- [ ] 3.5 Committen und veröffentlichen (Nutzer). Danach verschiebt der Nutzer die weiteren Posts im Takt der früheren Trips (alle 1 bis 3 Tage, je ein Aufruf des Move-Scripts).

Ergebnis: Der erste Post ist live, der Trip ist im Menü und in der Sitemap.

## Etappe 4: Englische Fassung
Verantwortlich: Kiro, Nutzer prüft. Startet nach Etappe 2, sinnvoll nach Etappe 3, weil Menü und Sitemap dort entstehen (R7.1).

- [x] 4.1 Übersetzung der 23 Posts direkt nach `source/_travelblog/` (R7.2, R7.3). Das bestehende Script `translateReiseblogToTravelblog.php` wird dafür angepasst oder neu parametrisiert, ohne die Logik für alte Trips zu ändern.
- [x] 4.2 Englische Trip-Seiten `source/en/travelblog/2026-usa/index.html` und `photos.html.twig`, Menüpunkt "2026 USA" in `english.html.twig`, Sitemap-Einträge (R7.4).
- [x] 4.3 Nutzer prüft eine Stichprobe (Pointen, Eigennamen, Maßeinheiten wie Meilen und Fahrenheit, R7.5).
- [x] 4.4 Prod bauen, prüfen und committen (auf Auftrag).

Ergebnis: Alle Posts liegen auch unter `/en/travelblog/...`.

## Abhängigkeiten und Hinweise
- Etappe 2 beginnt erst, wenn Kiro Etappe 1 gemeldet hat. Etappe 3 beginnt erst, wenn der Nutzer Etappe 2 abgenommen hat.
- Der Umzug der Posts (Etappe 3) ändert Dateinamen nicht. Er setzt nur Frontmatter-Felder (`layout`, `sitemap`, `headline_type`, Kategorie).
- Beim Umzug prüft das Move-Script, ob `docs/familie/...` schon existiert. Vor dem ersten Umzug braucht es also einen Prod-Build mit den Familie-Posts (Etappe 3.1 und 3.4).
