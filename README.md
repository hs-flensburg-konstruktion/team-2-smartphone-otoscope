# Smartphone Otoscope — Team 2

A Design Engineering 3 project at Flensburg University of Applied Sciences. Team 2 is developing a compact smartphone otoscope and comparing two design concepts.

**3D print** · [Snapmaker U1 PETG project](source_files/Otoscope_U1_PETG.3mf) · [Druckeinstellungen (DE)](docs/druck.md)

**Assembly (DE)** · [Montagevideo (MP4)](assembly/assembly.mp4) · [Schritt-für-Schritt-Anleitung](assembly/)

**Final CAD** · [CAD and print files](source_files/) · [Assembly](assembly/Smartphone_Otoscope.sc) · [Grip components](source_files/grip_components/) · [Phone holder](source_files/phone_holder/) · [Print list](docs/bom.md#printed-parts)

## Repository structure

```text
.
├── archive/                   Earlier project files
│   ├── earlier-requirements/  Previous requirements lists
│   ├── german-originals/      Original German documents
│   ├── source_files/          Archive location for source files
│   └── technical-drawings/    Earlier drawings of the head and phone holder
├── assembly/                  Complete CAD assembly, video and assembly guide
├── docs/                      Project status, development log, and reference documents
│   └── requirements/          Consolidated requirements
└── source_files/              CAD files and exports
    ├── camera_model/          Fusion 360 models and STEP exports
    ├── grip_components/       Grip sleeve, cable spool and camera mount (SC, STEP, STL)
    └── phone_holder/          Clamp base, sliding jaw and knob (SC, STEP, STL)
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

The [phone holder](source_files/phone_holder/), including the clamp base, sliding jaw and adjustment knob, originally created by [Vedansh Goenka](https://vedanshblog.netlify.app/bike-phone-mount/) falls under the [Creative Commons - Attribution - Share Alike](https://creativecommons.org/licenses/by-sa/4.0/) license.

All other CAD-Files, this includes files created with [solidcraft](https://solidcraft.io/), can be used freely and fall under the [CERN-OHL](https://cern-ohl.web.cern.ch/) License.

All texts and pictures in this repository are under the [CC BY-SA](https://creativecommons.org/licenses/by-sa/4.0/deed.de) License.
