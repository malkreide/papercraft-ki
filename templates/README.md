# Vorlagen (Templates)

Dieses Verzeichnis enthält wiederverwendbare Vorlagen für den Workflow.

## Verzeichnisstruktur

```
templates/
├── comfyui/          # ComfyUI-Workflow-Dateien (.json)
│   ├── text-to-3d-basic.json            (Roadmap)
│   └── image-to-3d-triposr.json         (Roadmap)
├── inkscape/         # Inkscape-Vorlagen (.svg)
│   ├── legende-zyklus1.svg      # Legende mit Icons für 5–7-Jährige
│   ├── legende-zyklus2.svg      # Legende mit Text für 8–12-Jährige
│   ├── farbschema-standard.svg  # Standard-Farbkodierung (Roadmap)
│   └── symbole-matching.svg     # Symbol-Paare für Laschen-Zuordnung (Roadmap)
└── blender/          # Blender-Presets
    ├── decimate-kinderfreundlich.py  # Preset: Planar, Angle 15° (Roadmap)
    └── seams-fahrzeug.py             # Beispiel-Seams für Fahrzeugtypen (Roadmap)
```

## Nutzung

### ComfyUI-Workflows

Die `.json`-Dateien per Drag & Drop in die ComfyUI-Oberfläche ziehen. Checkpoints und Custom Nodes müssen separat installiert sein (siehe [docs/INSTALLATION.md](../docs/INSTALLATION.md)).

### Inkscape-Vorlagen

Die SVG-Vorlagen in Inkscape öffnen und Elemente per Copy-Paste in den eigenen Bastelbogen übernehmen.

`legende-zyklus1.svg` enthält vier Zeilen (Schneiden, Bergfalte, Talfalte, Kleben) als Icons; die grauen Wörter sind für die begleitende erwachsene Person. Zeilen, die auf dem Bogen nicht vorkommen, löschen. `scripts/make_wuerfel_final.py` liest die Vorlage direkt und lässt nicht benötigte Zeilen automatisch weg.

`legende-zyklus2.svg` (80 × 57 mm) enthält die gleichen vier Zeilen mit Fachbegriff und kurzer Anweisung sowie eine fünfte Zeile «Nummern» (5 klebt auf 5). Arbeitet der Bogen mit Farbsymbolen statt Zahlen, diese Zeile löschen. Beim Einfügen nicht skalieren: Die Musterlinien zeigen die Strichmuster 5/3 mm und 3/3 mm in Originalgrösse. Die Skripte unter `scripts/` verwenden diese Vorlage noch nicht. Mit Kindern ist sie noch nicht erprobt.

### Blender-Presets

Die Python-Skripte in Blenders Scripting-Tab laden und ausführen, oder als Add-on installieren.
