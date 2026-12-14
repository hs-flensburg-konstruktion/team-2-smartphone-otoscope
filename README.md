# Smartphone Otoscope — Team 2

A Design Engineering 3 project at Flensburg University of Applied Sciences. Team 2 is developing a compact smartphone otoscope and comparing two design concepts.

**3D print** · [3MF project](source_files/Otoscope_U1_PETG.3mf) · [Druckeinstellungen (DE)](docs/druck.md)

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

The [repository licence notice](LICENSE) lists the applicable terms and third-party credits.

| Files | Terms |
| --- | --- |
| Original Team 2 hardware, including the [grip components](source_files/grip_components/) | [CERN-OHL-W-2.0](LICENSES/CERN-OHL-W-2.0.txt) |
| [Phone holder](source_files/phone_holder/) adapted from [Vedansh Goenka’s design](https://vedanshblog.netlify.app/bike-phone-mount/) | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) |
| Original project text and images | [CC BY-SA 4.0](LICENSES/CC-BY-SA-4.0.txt) |
| [Camera references](source_files/camera_model/), archived Fusion Education files and corresponding exports | Non-commercial use only. See [Autodesk terms](https://www.autodesk.com/company/terms-of-use/en/offering-types-and-benefits). |

The assembly and 3MF print project combine parts under different terms. Keep the notices for both the grip and phone holder when sharing them.
