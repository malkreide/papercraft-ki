# Changelog

Alle wesentlichen Änderungen an diesem Projekt werden in dieser Datei festgehalten.

Das Format folgt [Keep a Changelog](https://keepachangelog.com/de/1.0.0/),
die Versionierung [Semantic Versioning](https://semver.org/lang/de/).

## [Unreleased]

### Geplant
- Projekt A (Würfel): Durchlauf mit einem 5-jährigen Kind
- Weitere Inkscape-Vorlagen (Farbschema, Symbole) in `templates/inkscape/`
- Beurteilungsraster (`docs/BEURTEILUNGSRASTER.md`) im Unterricht erproben und Stufenbeschreibungen nachführen

### Added
- `docs/BEURTEILUNGSRASTER.md`: Beurteilungsraster für Lehrpersonen, Zyklus 1 (9 Kriterien, ausgelegt auf den Würfel) und Zyklus 2 (8 Grundkriterien, 4 Zusatzkriterien mit digitalem Anteil), je mit drei Stufen, dazu Kopiervorlage pro Kind; nur Codes aus der geprüften Matrix in `docs/LEHRPLAN21.md`; Entwurf, noch nicht im Unterricht erprobt. Verlinkt in `README.md`, `README.en.md`, `docs/LEHRPLAN21.md` und `docs/PAEDAGOGIK.md`
- `templates/inkscape/legende-zyklus2.svg`: Legende mit Fachbegriffen und kurzen Anweisungen für Zyklus 2 (Schnittlinie, Bergfalte 5/3 mm, Talfalte 3/3 mm, Klebelasche, Nummern); noch nicht mit Kindern erprobt
- Protokollbogen für Würfel-Durchläufe (`examples/01-wuerfel-einstieg/protokollbogen.svg`, `.pdf`; A4, eine Seite, ein Bogen pro Kind und Würfel): erfasst die in Durchlauf 1 fehlenden Angaben (Druckdatei und Skalierung, Kantenlänge, Klebstoff, Variante je Kind) sowie Hilfe je Arbeitsschritt, Verständnis der Legende und ob das Kind Ziffern schon lesen kann
- `examples/01-wuerfel-einstieg/README.md`: Abschnitt «Durchlauf protokollieren»; Durchlauf 2 verweist auf den Protokollbogen

### Changed
- `docs/LEHRPLAN21.md`: MI-Kompetenzstufen gegen die Kompetenz-Poster Medien und Informatik (Zyklus 1 und 2) geprüft und auf Stufenebene zugeordnet: MI.1.3.b/c/d/e, MI.2.2.a/e, MI.2.3.j/k, je mit Wortlaut, Zyklus und Poster-Zeile; Titel nach Poster korrigiert («Algorithmen», «Informatiksysteme»)
- `docs/LEHRPLAN21.md`: MI-Codes folgen der Online-Fassung (Vorlage und Zürcher Fassung identisch), weil das Poster zusätzliche, teils gleichlautende Zeilen führt und die Buchstaben dort verschoben sind; Abweichung im Verifizierungsstand dokumentiert
- `docs/LEHRPLAN21.md`: Zuordnung «Eingabe → Verarbeitung → Ausgabe» bei MI.2.2 gestrichen (erst Zyklus 3, MI.2.3.l); Zuordnung «Funktionsweise des KI-Modells» bei MI.2.3 gestrichen (keine Stufe in Zyklus 1–2), ersetzt durch MI.2.3.j (Speicherorte lokal oder Internet) und MI.2.3.k (Leistungseinheiten); Fragen bleiben als Gesprächsanlass ohne Code
- `docs/LEHRPLAN21.md`, `README.md`: MA-Codes und -Zyklen auf die Online-Fassung umgestellt (vorher Poster-Buchstaben): MA.2.A.1.b → .a, MA.2.A.1.d → .c, MA.2.A.2.f → .c, MA.2.A.1.f → .e, MA.2.A.1.g → .f, MA.2.A.1.j → .h (Zyklus 2–3), MA.2.A.2.i → .f, MA.2.B.1.e → .d (1–2), MA.2.C.1.f → .e, MA.2.C.1.i → .g, MA.2.C.1.j → .h (2–3), MA.2.C.2.f → .d (1–2), MA.2.C.2.j → .g (2–3); MA.2.B.2.b unverändert. Achtung: MA.2.A.2.f bezeichnet jetzt «reale Körper verschieben, kippen, drehen» (vorher «zerlegen und zusammensetzen»). Ausgelassene Teilsätze einer Stufe mit «…» markiert
- `docs/LEHRPLAN21.md`: Verifizierungsstand neu gegliedert (Wortlaut nach Poster, Codes und Zyklen nach Online-Fassung, Vorlage und Zürcher Fassung identisch); vollständiger TTG-Abgleich zeigt 4 abweichende Zeilen
- `docs/LEHRPLAN21.md`: Vier TTG-Zeilen auf die Online-Fassung umgestellt: TTG.2.A.2.c → .b, TTG.2.B.1.2e → .2d (Zyklus 2–3), TTG.2.C.1.2c → .2b; TTG.2.B.1.1b von Zyklus 1 auf 1–2. Die übrigen 27 TTG-Zeilen stimmten bereits
- `docs/LEHRPLAN21.md`: Zyklus 1 um MI.2.2.a (formale Bastelanleitung befolgen) ergänzt; Zyklus 2 nennt MI.2.3.j und MI.2.3.k statt MI.2.3
- `README.md`, `README.en.md`, `docs/WORKFLOW.md`: MI-Angaben und Hinweis auf abweichende Stufenbuchstaben nachgeführt
- `docs/LEHRPLAN21.md`, `README.md`: MI.2.3.j und MI.2.3.k korrigiert von Zyklus 2 auf 2–3 (online «Auftrag 3. Zyklus» mit Übergang aus Zyklus 2); in Zyklus 2 neu MI.2.2.e als Kernkompetenz, MI.2.3.j/k als Übergang zu Zyklus 3; «Lesehilfe Zyklus» ergänzt
- `README.md`, `README.en.md`: Satz zum Prüfprinzip nachgeführt (Wortlaut nach Poster, Codes und Zyklen nach Online-Fassung)
- `CLAUDE.md`: Prüfregel Lehrplan 21 präzisiert: Wortlaut gegen die Kompetenz-Poster, Code und Zyklus gegen die Online-Fassung (Vorlage, für Zürich zh.lehrplan.ch); Übergangsstufen als «1–2» bzw. «2–3»

## [0.2.0] - 2026-12-18

Erstes Beispielprojekt (Würfel) real durchlaufen und dokumentiert.

### Added
- Foto des gebauten Würfels (Variante Würfelaugen) in `examples/01-wuerfel-einstieg/durchlauf-1-foto.jpg`, auf 1200 px verkleinert, ohne Metadaten
- `examples/01-wuerfel-einstieg/`: Würfel-Bastelbogen für 5–6-Jährige (`wuerfel.obj`, `wuerfel-unfolded.svg`, `wuerfel-final.svg`, `wuerfel-final.pdf`, Vorschau-PNG), headless erzeugt
- `scripts/unfold_obj.py`: OBJ headless mit Blender und Paper Model entfalten
- `scripts/add_tabs.py`: Trapezlaschen (Standard 15 mm, 45°) und Linienkodierung nach README «Schritt 4», Ersatz für Tabgen mit Überlappungsprüfung
- `scripts/make_wuerfel_final.py`: Zahlen 1–6 (Gegenseiten ergeben 7), Legende und A4-Layout für den Würfel
- `templates/inkscape/legende-zyklus1.svg`: Legende mit Icons für Zyklus 1
- Würfel-Variante mit Würfelaugen statt Ziffern (`wuerfel-augen-final.*`, `scripts/make_wuerfel_final.py --motiv augen`)

### Changed
- Würfel, Durchlauf 1: Ziffern und Würfelaugen funktionierten gleich gut; Vergleich für 5-Jährige in Durchlauf 2 verschoben
- Würfel, Durchlauf 1: Laschen passten gut, wenig Hilfe nötig; 15-mm-Laschen damit für 6 (und 8) Jahre bestätigt, für 5 Jahre weiter offen; offener Punkt «Laschen stossen innen an» entfällt
- Würfel, Durchlauf 1: präzisiert, dass die ca. 30 Min. je Würfel gelten (beide Kinder gleichzeitig, jedes einen Würfel)
- Würfel, Durchlauf 1 ergänzt (Kinder 6 und 8 Jahre, ca. 30 Min., 160 g/m²): Bastelzeit für Projekt A im `README.md` von 20 auf ca. 30 Min. korrigiert; 160 g/m² bestätigt; 15-mm-Laschen für 5–6 Jahre bleiben Heuristik
- Würfel-Beispiel erstmals mit Kindern gebaut (beide Varianten): «Durchlauf 1» in `examples/01-wuerfel-einstieg/README.md`, Status in `README.md` und `README.en.md` nachgeführt; Messwerte noch nicht erfasst, Heuristiken unverändert
- `scripts/README.md`: Windows-Pfade nachgetragen (Blender 5.2, Python 3.13.8); Inkscape auf dem Windows-Rechner noch nicht gefunden
- Würfel-Beispiel auf 55 mm Kantenlänge vergrössert (vorher 50 mm); Mindestabstand Netz–Legende in `scripts/make_wuerfel_final.py` von 5 auf 4 mm, damit beides auf A4 passt
- `docs/PAEDAGOGIK.md`: Linienstil der Faltlinien an README und WORKFLOW angeglichen (Bergfalte gestrichelt 5/3 statt Strich-Punkt, Talfalte gestrichelt 3/3)

## [0.1.0] - 2026-10-08

### Added
- Dokumentation des fünfstufigen Workflows: Generieren → Vereinfachen → Entfalten → Gestalten → Bauen
- `docs/LEHRPLAN21.md`: Kompetenzmatrix TTG, Mathematik und MI, gegen die Kompetenz-Poster des Lehrplan 21 (Zyklus 1 und 2) abgeglichen
- `docs/PAEDAGOGIK.md`: Feinmotorik, räumliches Vorstellungsvermögen, Zone der nächsten Entwicklung, Differenzierung
- `docs/WORKFLOW.md`: technischer Deep-Dive inkl. Vergleich der offenen 3D-Modelle (Stand Oktober 2026)
- `docs/INSTALLATION.md`: Blender, Inkscape (Tabgen via MightyScape), Blockbench, TripoSR, TRELLIS.2, ComfyUI
- Zwei Einstiegsprojekte (Würfel ab 5 Jahren, LKW ab 7 Jahren) als Beschreibung
- Workshop-Format (90 Min.) und Differenzierungshinweise für Lehrpersonen
