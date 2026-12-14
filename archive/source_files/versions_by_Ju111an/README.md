# Julian’s otoscope prototypes

These snapshots document design decisions. For a new build, use the current [grip components](../../../source_files/grip_components/) and [assembly](../../../assembly/). See the [project status](../../../docs/project-status.md) for test results.

## October 2026 · Split grip

The [left and right grip halves](october/) are available as STEP and STL files. They show how the first concept enclosed the cable and controller. The December prototypes restart at V1.

## December 2026 · Grip and camera development

- [First iterations and assembly](december/261204_V1/) — keep these files together. The saved assembly shows an earlier camera mount than the separate model. Updating its references may change the assembly.
- [Camera mount revision](december/camera_revision/) — the filenames repeat those in the first folder. Both historical camera STEP files import with a second body without measurable solid volume. Use them for visual comparison only.
- [Cable drums](december/drums/) — the original STEP names were reversed. The pairs below match by volume and surface area.
- [Other variants](december/variants/) — sleeve, stems and an unnamed two-body export. The native stem revision has a different volume from the similarly named STEP file.

| Archive pair | Original SolidCraft file | Original STEP file |
| --- | --- | --- |
| Drum_A | Grifftrommel.sc | Grifftrommel Kopie.step |
| Drum_B | Grifftrommel Kopie.sc | Grifftrommel.step |

## Licensing

The [repository licence](../../../LICENSE) applies. Original team hardware is covered by CERN-OHL-W-2.0.
