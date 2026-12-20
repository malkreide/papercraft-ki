# Projekt A: «Der erste Würfel» (ab 5 Jahren)

> **Stand 7. November 2026: digital erzeugt und einmal mit Kindern gebaut.** Die Dateien sind headless mit Blender, Paper Model und Inkscape entstanden. Beide Varianten wurden in [Durchlauf 1](#durchlauf-1) von Kindern (6 und 8 Jahre) gebaut, ca. 30 Min. auf 160 g/m², Laschen passten gut, wenig Hilfe nötig.

<p align="center">
  <img src="wuerfel-final-preview.png" alt="Vorschau des Würfel-Bastelbogens: Kreuznetz mit sechs farbigen Flächen 1 bis 6, grauen Klebelaschen mit Tropfen und Legende unten rechts" width="380">
  <img src="wuerfel-augen-final-preview.png" alt="Variante mit Würfelaugen statt Ziffern" width="380">
</p>

## Zielgruppe

- Kindergarten / 1. Klasse (5–6 Jahre), mit erwachsener Begleitung beim Schneiden
- Gestaltung nach [docs/PAEDAGOGIK.md](../../docs/PAEDAGOGIK.md), Abschnitt «5–6 Jahre»: 6 Flächen, nur gerade Schnittlinien, Laschen 15 mm trapezförmig, Icons statt Text

## Dateien

| Datei | Inhalt | Erzeugt mit |
|---|---|---|
| `wuerfel.obj` | Würfel, Kantenlänge 1 Einheit | Von Hand geschrieben (entspricht einem Blockbench-Würfel) |
| `wuerfel-unfolded.svg` | Entfaltetes Netz mit kleinen Paper-Model-Laschen | `scripts/unfold_obj.py` (Blender 4.0.2, Paper Model 1.2) |
| `wuerfel-final.svg` | Fertiger Bogen, Inkscape-Ebenen, editierbar | `scripts/make_wuerfel_final.py` |
| `wuerfel-final.pdf` | Druckfertig, A4 hochkant, Text in Pfade umgewandelt | Inkscape 1.2.2 |
| `wuerfel-final-preview.png` | Vorschau 150 dpi | Inkscape 1.2.2 |
| `wuerfel-augen-final.svg`, `.pdf`, `-preview.png` | Variante mit Würfelaugen statt Ziffern | `scripts/make_wuerfel_final.py --motiv augen`, Inkscape 1.2.2 |
| `protokollbogen.svg`, `.pdf` | [Protokollbogen](#durchlauf-protokollieren) für weitere Durchläufe, A4, eine Seite | SVG ist die Quelle (in Inkscape bearbeiten), PDF mit Inkscape 1.2.2 |

## Einstellungen

| Parameter | Wert | Quelle |
|---|---|---|
| Kantenlänge | 55 mm (Paper Model `--scale 18.181818` = 1000/55); grösster Wert, bei dem Netz und Legende mit 10 mm Rand auf A4 passen | PAEDAGOGIK: mindestens 5 cm |
| Netzform | Kreuz (3 × 4 Flächen), von Paper Model gewählt | – |
| Papierformat | A4 hochkant, 10 mm Rand | README «Schritt 4» |
| Schnittlinien | Schwarz, 0,8 mm, durchgezogen | README «Schritt 4» |
| Faltlinien | Rot gestrichelt (5/3, je Linie gestreckt), 0,5 mm – alle 5 Flächenfalten und 7 Laschenfalten sind Bergfalten | WORKFLOW «Linienstile» |
| Klebelaschen | 7 Stück, 15 mm hoch, Trapez 45°, grau mit Klebetropfen | PAEDAGOGIK «5–6 Jahre» |
| Flächen | Zahlen 1–6, Schrift Andika Bold (≈ 28 mm Ziffernhöhe), helle Flächenfarben; Gegenseiten ergeben 7 wie beim Spielwürfel; die 6 ist unterstrichen | – |
| Würfelaugen (Variante) | Durchmesser 18 % der Kante (≈ 10 mm), Anordnung wie beim Spielwürfel, gleiche Flächenfarben und Gegenseiten-Summe 7 | – |
| Legende | `templates/inkscape/legende-zyklus1.svg`, ohne Talfalte (kommt nicht vor) | – |

Die Laschen sitzen nur an einer Kante je Klebepaar (7 statt 14). Welche Kante, entscheidet Paper Model aus dem 3D-Modell; `scripts/add_tabs.py` vergrössert diese Laschen auf 15 mm und prüft, dass sich keine überlappen.

## Neu erzeugen

PowerShell, jeweils eine Zeile, aus dem Repo-Stammverzeichnis:

```powershell
blender --background --python scripts/unfold_obj.py -- examples/01-wuerfel-einstieg/wuerfel.obj examples/01-wuerfel-einstieg/wuerfel-unfolded.svg --scale 18.181818
python scripts/make_wuerfel_final.py examples/01-wuerfel-einstieg/wuerfel-unfolded.svg examples/01-wuerfel-einstieg/wuerfel-final.svg
python scripts/make_wuerfel_final.py examples/01-wuerfel-einstieg/wuerfel-unfolded.svg examples/01-wuerfel-einstieg/wuerfel-augen-final.svg --motiv augen
inkscape examples/01-wuerfel-einstieg/wuerfel-final.svg --export-type=pdf --export-text-to-path --export-filename=examples/01-wuerfel-einstieg/wuerfel-final.pdf
inkscape examples/01-wuerfel-einstieg/wuerfel-final.svg --export-type=png --export-dpi=150 --export-background=white --export-filename=examples/01-wuerfel-einstieg/wuerfel-final-preview.png
```

Für die Augen-Variante dieselben zwei `inkscape`-Zeilen mit `wuerfel-augen-final` statt `wuerfel-final`.

Den Protokollbogen nach einer Änderung am SVG neu als PDF ausgeben:

```powershell
inkscape examples/01-wuerfel-einstieg/protokollbogen.svg --export-type=pdf --export-text-to-path --export-filename=examples/01-wuerfel-einstieg/protokollbogen.pdf
```

Zum Bearbeiten des SVG in Inkscape sollte die Schrift [Andika](https://software.sil.org/andika/) (SIL, Open Font License) installiert sein; sonst fällt Inkscape auf eine Ersatzschrift zurück. Das PDF ist davon unabhängig.

## Drucken und Bauen

- Papier 160–200 g/m² (160 g/m² in Durchlauf 1 erprobt), **in Originalgrösse (100 %)** drucken, nicht «an Seite anpassen»
- Ablauf (Vorschlag; in Durchlauf 1 nicht Schritt für Schritt protokolliert): ausschneiden, Erwachsene helfen an den Laschenecken → alle roten Linien nach hinten falten → Laschen mit Klebestift einstreichen → zusammenkleben

## Durchlauf protokollieren

Für jeden weiteren Bau gibt es einen [Protokollbogen](protokollbogen.pdf) (A4, eine Seite), der während des Bastelns ausgefüllt wird: **ein Bogen pro Kind und Würfel**. Er fragt die Angaben ab, die in Durchlauf 1 «nicht erfasst» blieben (Druckdatei und Skalierung, nachgemessene Kantenlänge, Klebstoff, welches Kind welche Variante), dazu:

- Hilfe je Arbeitsschritt (Kind allein, mit Hilfe, von Erwachsenen gemacht) und Bastelzeit mit Start, Ende und Pausen
- ob die Symbole der Legende (Schneiden, Bergfalte, Kleben) ohne Erklärung verstanden wurden
- ob das Kind die Ziffern 1–6 schon lesen kann – ohne diese Angabe lässt sich die Frage «Ziffern oder Würfelaugen» für Jüngere nicht beantworten
- Laschen, Ergebnis und eine wörtliche Rückmeldung des Kindes

Keine Namen eintragen; Fotos nur ohne erkennbare Gesichter. Danach die Werte als «Durchlauf N» in diese Datei übertragen, leere Felder als «nicht erfasst». Was sich bestätigt, wird anschliessend ins Haupt-README übernommen.

## Durchlauf 1

Erster realer Bau, vor dem 7. November 2026, mit zwei Kindern (6 und 8 Jahre). Beide Varianten (Ziffern und Würfelaugen) wurden gebaut; beide Würfel liessen sich fertigstellen. Rückmeldung: «Hat super funktioniert.»

<p align="center">
  <img src="durchlauf-1-foto.jpg" alt="Gebauter Papierwürfel, Variante Würfelaugen, auf einem Holztisch: oben die Fünf, seitlich die Sechs und die Drei" width="380">
</p>

| Angabe | Wert |
|---|---|
| Varianten | Ziffern und Würfelaugen, je ein Würfel |
| Ergebnis | beide fertig gebaut |
| Druckdatei und Skalierung | nicht erfasst |
| Papier | 160 g/m² |
| Kantenlänge am Papier | nicht erfasst (Sollwert 55 mm) |
| Bastelzeit | ca. 30 Min. je Würfel; beide Kinder haben gleichzeitig gebaut, jedes Kind einen Würfel |
| Alter der Kinder | 6 und 8 Jahre; welches Kind welche Variante gebaut hat, ist nicht erfasst |
| Hilfe durch Erwachsene | wenig |
| Laschen (15 mm) | passten gut; Probleme im Würfelinneren nicht gemeldet |
| Klebstoff | nicht erfasst |
| Ziffern oder Augen besser | beide funktionierten gleich gut |

Was das für die Angaben im Haupt-README heisst:

- **Bastelzeit:** Geschätzt waren 20 Min., gebraucht wurden ca. 30 Min. Im Haupt-README auf «ca. 30 Min.» korrigiert. Die 30 Min. gelten je Würfel (gleichzeitig gebaut, jedes Kind einen), gerundet, für 6- und 8-Jährige zusammen; ein Unterschied zwischen den beiden ist nicht erfasst. Wie lange 5-Jährige brauchen, ist offen.
- **Papier 160 g/m²:** hat funktioniert, bestätigt. 200 g/m² ist nicht erprobt.
- **Laschen 15 mm für 5–6 Jahre:** für 6 Jahre bestätigt (passten gut, wenig Hilfe nötig), ebenso für 8 Jahre. Für 5 Jahre nicht geprüft, dort bleibt es Heuristik.
- **Ziffern oder Würfelaugen:** Beide Varianten funktionierten gleich gut; keine ist vorzuziehen. Ob das Mengenbild der Augen jüngeren Kindern, die Ziffern noch nicht sicher lesen, einen Vorteil bringt, ist mit 6 und 8 Jahren nicht geprüft.

## Offene Punkte

- Durchlauf 2 mit einem 5-jährigen Kind, protokolliert mit dem [Protokollbogen](protokollbogen.pdf): Laschen, Hilfe, Bastelzeit, Ziffern oder Würfelaugen
