# Smartphone Otoscope — Team 2

A Design Engineering 3 project at Flensburg University of Applied Sciences. Team 2 is developing a compact smartphone otoscope and comparing two design concepts.

**Assembly (DE)** · [Montagevideo (MP4)](docs/assembly.mp4) · [Schritt-für-Schritt-Anleitung](docs/montage.md)

**Final CAD** · [SolidCraft assembly and linked parts](final/solidcraft/) · [STEP](final/step/) · [STL](final/stl/) · [Phone holder](final/phone_holder/) · [Print list](docs/bom.md#printed-parts)

## Repository structure

```text
.
├── archive/                   Earlier project files
│   ├── earlier-requirements/  Previous requirements lists
│   ├── german-originals/      Original German documents
│   ├── source_files/          Archive location for source files
│   └── technical-drawings/    Earlier drawings of the head and phone holder
├── docs/                      Project status, development log, and reference documents
│   └── requirements/          Consolidated requirements
├── final/                     Current assembly and manufacturing files
│   ├── phone_holder/          Clamp base, sliding jaw and knob (SC, STEP, STL)
│   ├── solidcraft/            Assembly, grip, spool and camera mount
│   ├── step/                  Assembly and remaining part exports
│   └── stl/                   Assembly and remaining print files
└── source_files/
    └── camera_model/          Fusion 360 models and STEP exports
```

## Design concepts and project status

- **Concept 1** uses a compact head assembly with integrated bend protection and a fixed clamp.
- **Concept 2** uses a modular design with a separate handle and adapter sleeve. The first 3D print revealed dimensions and fits that need adjustment.

## Documentation

- [Bill of materials, print files and camera apps](docs/bom.md)
- [Project status and development log](docs/project-status.md)
- [Consolidated requirements](docs/requirements/requirements.md)
- [Functional structure](docs/functional-structure.docx)
- [Archive of earlier project files](archive/README.md)

## License

All CAD-Files created with Fusion, this includes *.f3d* and *.f3z* and the accociated files with the same name, are not to be used commercially. Because they were made with the "Autodesk education edition" and thus follow the [License Agreement by Autodesk](https://www.autodesk.com/company/legal-notices-trademarks/access-use/subscription-offerings).

The [phone holder](final/phone_holder/), including the clamp base, sliding jaw and adjustment knob in [final](final/), originally created by [Vedansh Goenka](https://vedanshblog.netlify.app/bike-phone-mount/) falls under the [Creative Commons - Attribution - Share Alike](https://creativecommons.org/licenses/by-sa/4.0/) license.

All other CAD-Files, this includes files created with [solidcraft](https://solidcraft.io/), can be used freely and fall under the [CERN-OHL](https://cern-ohl.web.cern.ch/) License.

All texts and pictures in this repository are under the [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/deed.de) License.
