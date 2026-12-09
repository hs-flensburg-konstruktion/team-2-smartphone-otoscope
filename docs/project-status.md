# Smartphone Otoscope — Project Status and Development Log

Team 2 is developing a compact smartphone otoscope and comparing two approaches to its housing, handling, and assembly. The project is documented in the [consolidated requirements](requirements/requirements.md) and [functional structure](functional-structure.docx).

## Design concepts

- **Concept 1** uses a compact head assembly with integrated bend protection and a fixed clamp. It consists of a head housing, a cable guide, a camera head, and a retainer. The compact layout protects the cable from kinking at the point where it exits the head.
- **Concept 2** uses a modular design with a handle and a separate adapter sleeve. It consists of a speculum, a head housing, a handle, a camera insert, a pin, and a camera head. The head housing separates completely from the handpiece for ergonomic handling and flexible assembly.

## Components and procurement

| Concept | Parts designed in CAD and produced by 3D printing |
|---|---|
| 1 | Head, cable guide, and retainer |
| 2 | Speculum, head housing, handle, and camera insert |

Purchased components include an [endoscope camera module with USB cable](https://www.amazon.de/dp/B07R6PPGQY), [GUCK disposable ear specula](https://www.doccheckshop.de/p/100167-3-einweg-ohrtrichter-guck/), and [standard disposable specula](https://www.doccheckshop.de/p/103157-0-einmal-trichter/).

## Weekly development log

These Tuesday entries were reconstructed from the Design Engineering 3 lecture schedule and the team's project records.

### 8 December 2026 — Repository and documentation

- Moved the project files into Team 2’s repository. On 9 December, `ju111an` translated the current documentation and functional structure into English and indexed the earlier requirements, drawings, and German originals in the archive. [Project README](../README.md) · [Archive](../archive/README.md)
- Consolidated the mandatory requirements, design preferences, and open checks in one Markdown file. Recorded USB power and data and a bottom-loading cassette with two cable layers inside the handle and room for more below. [Consolidated requirements](requirements/requirements.md)
- Next prototype check is to fit the complete 5 m cable with the original connectors and controller, then check bend radii, cassette insertion, and removal. Use the results to refine the assembly instructions for an independent build.

### 1 December 2026 — Documentation and validation planning

- The documentation sprint called for an English README, editable CAD files and STEP exports, a parts list with quantities and sources, and print and assembly instructions.
- Planned validation was to have someone outside the team try the prototype and observe grip comfort, cable handling, and live video while recording any issues for the next revision.

### 24 November 2026 — Fit and print preparation

- The FabLab review focused on whether the printed parts assembled freely and their snap fits held securely. The phone holder and camera insert were useful checkpoints for dimensional fit.
- Planned the final print check around clearances, part orientation, and whether assembly could be repeated with consistent results.

### 17 November 2026 — Cable routing and structural refinement

- The refinement sprint focused on reducing material while keeping the handle stiff enough to resist bending and twisting during use.
- The cable routing task was to allow enough space near the exit for a gradual bend and protect the connector from being pulled during handling.

### 10 November 2026 — CAD detail and drawings

- Prepared technical drawings for the first main components in accordance with DIN ISO. Specified geometric tolerances and clearances at mating surfaces and snap hooks so the FDM-printed parts could be assembled and adjusted without binding.
- Detailed the phone holder and insert. The internal guide rail positions and friction-clamps the phone, cutouts reduce material and weight, and the tilt improves screen readability.
- Detailed the stepped, angled camera passage, USB cable route, and tapered mount for disposable ear specula. The 2D views use full cross-sections and main assembly item numbers. Further component detailing was planned for later iterations.

### 3 November 2026 — First print findings and iteration

- The first Concept 2 print exposed fit and tolerance issues. The next CAD pass was to correct those dimensions before reprinting.
- Planned a first print of Concept 1 to assess handling and cable-guide fit, then to refine the requirements and functional structure using the initial print findings.
- Planned to print and assemble the revised parts for both concepts, compare them, and select the final design.

### 27 October 2026 — Prototype review and fit checks

- The review focused on fit between printed parts, snap engagement, and whether the housing could be opened and reassembled easily.
- The next prototype task was to check space for the USB endoscope and its cable against the CAD model and record any interference for the next revision.

### 20 October 2026 — Prototyping and design for disassembly

- The prototyping session focused on snap fits and screw-free joints so the head and camera could be reached for cleaning or maintenance.
- The first fit check was to compare the printed housing and camera insert with the actual components before committing to tighter clearances.

### 13 October 2026 — Physician interview and early concepts

- The physician interview was the focus of the session. Relevant questions for the otoscope covered one-handed handling, cleaning, and what the user needs to see on the phone during an examination.
- The follow-up task was to start CAD drafts and list the components to order, including the endoscope camera and disposable specula.

### 6 October 2026 — Requirements and functional structure

- The requirements work focused on one-handed use, a clear image, a secure speculum mount, and a housing that can be printed and cleaned.
- The work was to map illumination, viewing, and image capture and transfer in the functional structure and prepare questions about required features for the physician interview. [Functional structure](functional-structure.docx)

### 29 September 2026 — Reference design and CAD analysis

- The first sprint called for reviewing the Glia otoscope CAD and mapping the interface between the existing speculum mount and the new digital head.
- The CAD check was to identify the space needed for the camera and cable and flag print constraints such as thin walls, overhangs, and tight fits.

### 22 September 2026 — Kickoff and project scope

- The kickoff introduced open hardware design and the project brief for a smartphone otoscope based on an existing open-source design.
- The starting task was to define the digital upgrade around the existing speculum interface and consider how a compact camera could send a usable image to a phone.
