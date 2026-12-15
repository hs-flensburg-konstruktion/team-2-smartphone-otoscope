# Smartphone Otoscope — Team 2

Team 2 at Flensburg University of Applied Sciences built a handheld prototype that displays a USB camera’s live image on a smartphone. The main design challenge was fitting the original 5 m cable into the handle while keeping the camera, controls and phone removable.

**3D print** · [3MF project](source_files/Otoscope_U1_PETG.3mf) · [Druckeinstellungen (DE)](docs/druck.md)

**Assembly (DE)** · [Montagevideo (MP4)](assembly/assembly.mp4) · [Schritt-für-Schritt-Anleitung](assembly/)

**Final CAD** · [CAD and print files](source_files/) · [Assembly](assembly/Smartphone_Otoscope.sc) · [Grip components](source_files/grip_components/) · [Phone holder](source_files/phone_holder/) · [Print list](docs/bom.md#printed-parts)

## How it works

The smartphone powers the camera and its LEDs over USB and displays the live video. The two halves of the camera mount guide the cable around the bend and hold the camera behind a replaceable ear speculum. Before inserting the camera, align the live image with a horizontal edge so the picture stays level when the phone is clamped in place.

The camera mount seats on the cable spool. The cable winds around the spool inside the grip sleeve. A short turn locks the bayonet, leaving the inline controller accessible on the side of the sleeve. The phone holder slides into two guides from the rear. Turning the knob secures the phone between the fixed and sliding jaws.

## Why the design changed

Shortening the cable meant soldering very fine wires. Keeping the original cable intact made it easier to replace the camera. We first wound the cable on an open spool, then added a clip-on sleeve. The V4 bayonet lets us open the handle and remove the spool without cutting the cable. We also revised the camera mount for printing and reduced its size in V3 to fit the handle. [Design history and team contributions (DE)](docs/project-status.md)

## Team test and next steps

The assembled prototype worked as intended in the team’s functional check. The Maxpow camera delivered a live image and the 4 mm DocCheck Guck speculum fitted the mount. The alternative Vorth camera remains untested. This check covers the prototype’s basic functions. Long-term cable durability and external user feedback remain open.

| Next change | How to check it |
| --- | --- |
| Move the inline controller from the grip sleeve to the cable spool. | Remove and reinstall the spool with the controller attached. Check that the buttons remain accessible and the cable stays slack. |
| Revise the cable guides to reduce the risk of wire breakage. | Check the bends at the camera mount and controller during repeated assembly. Look for pinching, sharp bends and strain on the connectors. |

### [GitHub Issues](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues)

- **Design improvements** — [Cable routing and strain relief](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/1), [controller mount](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/2) and [camera alignment guide](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/4)
- **Prototype tests** — [Printed phone holder fit](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/3) and [Vorth camera compatibility](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/5)
- **English translations** — [Assembly guide](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/6) and [printing guide](https://github.com/hs-flensburg-konstruktion/team-2-smartphone-otoscope/issues/7)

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
