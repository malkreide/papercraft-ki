# Papercraft-KI: Educational Papercraft with Open-Source AI

![Version](https://img.shields.io/badge/version-0.2.0-blue)
![License](https://img.shields.io/badge/license-MIT-green)

> Generate, unfold and build your own 3D paper models – entirely with free software and locally running AI, designed for children aged 5–12 and mapped to the Swiss curriculum (Lehrplan 21).

🇩🇪 [Deutsche Version (vollständig)](README.md)

> **This is a short summary.** The full documentation – pedagogical background, curriculum mapping, installation and workflow details – is in German, because the target audience is German-speaking teachers and parents in Switzerland. Contributions in English are welcome.

## Overview

This repository documents a complete FOSS pipeline for producing papercraft templates (nets of 3D objects) that children cut, fold and glue. The pipeline replaces proprietary tools such as Pepakura Designer with Blender, Inkscape and Blockbench, and optionally uses local image-to-3D models (TripoSR, TRELLIS.2) to turn a child's idea into a 3D object in seconds. No cloud services, no cost.

```
Idea ("a fire truck!")
  → 3D model: hand-built (Blockbench) or AI-generated (TripoSR / TRELLIS.2)
    → Blender reduces it to 20–50 faces
      → Paper Model add-on unfolds it into a net
        → Inkscape adapts lines, tabs and symbols for small hands
          → Print, cut, fold, glue
```

## Why

- **Fine motor skills:** cutting and folding train bimanual coordination; the workflow deliberately produces long, gentle cut lines and 10–15 mm glue tabs.
- **Spatial reasoning:** children experience the net of a solid physically – a concept the Swiss curriculum requires explicitly in Mathematics (MA.2.C.1: draw the net of cubes and cuboids by unrolling; MA.2.B.2: verify nets by folding).
- **AI literacy:** children see that AI is a tool with strengths and weaknesses, and that the reduction, the seams and the layout remain human decisions.
- **Differentiation:** difficulty is tuned through three parameters – polygon count, tab size, and optional pre-perforation with a cutting plotter.

## Curriculum mapping

The project maps each step to competencies of the Swiss [Lehrplan 21](https://v-fe.lehrplan.ch) in three subject areas: Textiles and Technical Design (TTG), Mathematics (Form and Space) and Media and Informatics. The wording was checked against the official competency posters for cycles 1 and 2. Codes and cycles follow the online version of the curriculum (template and Zurich version), because the posters partly letter the stages differently; the verification note explains the details. Details: [docs/LEHRPLAN21.md](docs/LEHRPLAN21.md) (German). A draft [assessment rubric](docs/BEURTEILUNGSRASTER.md) for teachers (cycles 1 and 2, German) builds on this mapping; it has not been tried in class yet.

## Software stack

| Step | Tool | Licence |
|---|---|---|
| Box modelling (no AI) | [Blockbench](https://www.blockbench.net/) | GPL-3.0 |
| Image → 3D, entry level | [TripoSR](https://github.com/VAST-AI-Research/TripoSR) | MIT |
| Image → 3D, quality tier | [TRELLIS.2](https://github.com/microsoft/TRELLIS) | MIT |
| Simplify, unfold | [Blender](https://www.blender.org/) + Export Paper Model add-on | GPL |
| Layout, tabs | [Inkscape](https://inkscape.org/) + Tabgen (MightyScape) | GPL |

The no-AI path (Blockbench → Blender → Inkscape) runs on any laptop and is the recommended starting point, especially for schools.

## Status

**v0.2 – documentation, first example tested.** The workflow is described but not yet tested end to end. The first example, the [cube sheet](examples/01-wuerfel-einstieg/), has been built once with children aged 6 and 8 in both variants: about 30 minutes per cube on 160 g/m² paper, the 15 mm tabs worked well and little adult help was needed; not yet tried with 5-year-olds. The other examples and templates are placeholders. First-hand reports and example projects are welcome.

## Project structure

```
papercraft-ki/
├── README.md              ← full documentation (German)
├── README.en.md           ← this summary
├── docs/
│   ├── LEHRPLAN21.md      ← curriculum mapping
│   ├── PAEDAGOGIK.md      ← pedagogical background
│   ├── BEURTEILUNGSRASTER.md ← assessment rubric for teachers (draft)
│   ├── WORKFLOW.md        ← technical deep dive, model comparison
│   └── INSTALLATION.md    ← tool setup
├── templates/             ← ComfyUI, Inkscape, Blender presets (roadmap)
├── examples/              ← example projects by difficulty (roadmap)
└── assets/                ← pipeline diagram
```

## Changelog

See [CHANGELOG.md](CHANGELOG.md) (German).

## Contributing

Contributions are welcome – see [CONTRIBUTING.md](CONTRIBUTING.md) (German). English contributions are fine; please keep German spelling Swiss (ss, not ß) in German files.

## Security

Documentation only, no executable code. Report problematic links or template files as described in [SECURITY.md](SECURITY.md) (German).

## License

MIT License – see [LICENSE](LICENSE).

## Author

Hayal Özkan · [malkreide](https://github.com/malkreide)

A private project. Not an official publication of any public authority or school.
