# Smartphone Otoscope Requirements

**Team 2, Design Engineering 3, Flensburg University of Applied Sciences**

The handheld otoscope combines an endoscope camera, illumination, a camera cable, a controller, and a smartphone. It must provide a digital view of the ear canal and allow users to capture and store photos and videos on the smartphone.

## Mandatory requirements

| ID | Area | Requirement and verification criterion |
|---|---|---|
| A-01 | Ear specula | A standard clamp mount must hold common disposable medical ear specula securely and allow them to be replaced. Select reference specula for fit testing. |
| A-02 | Head-to-handle interface | The optical head and handle must separate for maintenance. A positive-locking snap fit must secure the head without additional pins. |
| A-03 | Sensor probe | The updated requirements list sets a maximum size of **120 × 30 × 30 mm** for the compact probe. Define the probe's measurement boundaries before checking its dimensions. |
| A-04 | One-handed operation | The handle must be comfortable and secure to grip with one hand and resist slipping. Users must be able to guide and operate the otoscope one-handed. The smartphone, controller, and cable must keep the grip area and the view of the examination area clear. |
| A-05 | Weight and balance | The otoscope must weigh **no more than 300 g without the smartphone**. Include the camera, controller, and cable when weighing it. Keep the centre of gravity as close to the handle axis as possible so the device feels balanced in the hand. |
| A-06 | Smartphone mount | The mount must hold the smartphone securely and keep the screen readable and usable. It should accommodate different phone sizes with and without cases. Establish the size range through fit testing. |
| A-07 | Camera and image | The endoscope camera module must have a diameter of **5.0 mm or less**. The mount must secure the module and provide a clear, magnified view. |
| A-08 | Illumination | A controllable white LED ring must illuminate the field of view. Brightness and light colour must remain stable during operation. The functional structure specifies **at least 50 lx**. Measurement distance and permissible variation remain open. |
| A-09 | Power and data | The smartphone must power the camera and illumination directly over USB. Live video must transfer over the USB cable and be available as soon as the device is plugged in. |
| A-10 | App and media | The app must display live video and allow users to capture and store photos and videos. |
| A-11 | Cable storage | The design must accommodate the full **5 m cable with a diameter of 4.2 mm** in a compact, orderly layout, including the free lengths at both ends. The specified inner winding diameter is **20 mm**. Use the original cable to check for crushing, kinking, and tension at the connectors. |
| A-12 | Cable routing | One end of the cable must reach the camera head and the other must reach the controller near the handle. Users must be able to insert and remove the cable without damaging it. Transitions must protect the cable from kinking and relieve strain at the connectors. |
| A-13 | Controller | The controller must sit securely near the handle. Its controls and ports must remain usable with the intended grip and accessible for maintenance and assembly. |
| A-14 | Mechanical strength | The structure must support all components and withstand normal handling forces. The head, handle, cassette, controller, and smartphone must remain secured against loosening, twisting, and slipping. The updated requirements also specify resistance to a **2 m drop**. |
| A-15 | Operating environment | The device must operate at **10–45 °C** and meet at least **IP42** for protection against solid foreign objects and dripping water. Define which parts the rating covers when using an open cassette. |
| A-16 | Material resistance | UV-stabilised filament must protect the polymer from embrittlement. Relevant surfaces must resist the intended alcohol- and methanol-based agents. Specify the test agents, concentrations, and contact times. |
| A-17 | Hygiene and maintenance | The device must be easy to disassemble and reassemble for cleaning and maintenance. The camera, cable, and controller must be accessible. |
| A-18 | Manufacturing and assembly | A standard FabLab FDM printer must produce the parts reliably and repeatably. The updated requirements specify **PETG or PLA**. Mating parts must fit and function after printing. Assembly must be screw-free and adhesive-free, with no additional standard hardware. |
| A-19 | Project documentation | The repository must provide STEP-format CAD files, a bill of materials, and an assembly guide. |

## Desirable requirements

| ID | Area | Target |
|---|---|---|
| W-01 | Compactness | Keep the design compact and minimise the number of parts and moving joints. |
| W-02 | Manufacturing effort | Minimise print time, material use, and post-processing. |
| W-03 | Cleanable geometry | Use smooth, accessible surfaces and, where possible, radii of **at least 1 mm** to limit dirt traps. |
| W-04 | Recyclability | Use recyclable plastic where possible. |
| W-05 | Cost | Aim for a component budget of **up to €20**. Define which components the budget covers. |

## Handle and cassette design requirements

| Component | Requirement |
|---|---|
| Main handle | The grip area has an **outer diameter of 40 mm and a length of 130 mm**. |
| Winding | Two cable layers fit inside the handle around a **20 mm diameter** core. Additional layers are permitted in the lower section. |
| Cassette | The cassette can be inserted into and removed from the bottom of the handle. An open design is permitted. |

CAD prototype V13 has an open cassette measuring **75 mm in diameter by 34 mm in height** and three additional winding layers below the handle. These dimensions and the number of lower layers are prototype design values. To verify the design, assemble the entire cable path, including transitions and connections, with the original cable.

## Open decisions and verification

- **Dimensions and weight.** Define what the earlier **120 × 30 × 30 mm** probe limit applies to. Set the allowable overall dimensions and maximum weight for the fully assembled device with the smartphone. The older Markdown list gives **200–300 g**. The updated list sets a more specific upper limit for the otoscope without the smartphone.
- **Compatibility.** Define supported smartphone dimensions with cases, USB connectors, app platforms, and suitable disposable ear specula.
- **Cable and assembly.** Fit all 5 m of the original cable with the connectors and controller. Test free cable lengths, bend radii at transitions, insertion, release, and removal.
- **Mechanical tests.** Set test forces for the mount and latches, the number of insertion cycles, and the 2 m drop test setup. Check the handle wall, print tolerances, and retention force on the printed prototype.
- **Optics and environment.** Define the measurement conditions for 50 lx, the scope of IP42, and the agents and procedures for cleaning and material testing.

## Sources and design references

- Priorities and limits primarily follow the newer of the two earlier Word requirements lists. It replaced the earlier Bluetooth and five-hour battery approach with USB power and data. A **€20 budget target** replaced the earlier **€12 requirement**. PETG and PLA are the current material options.
- The functional structure adds image storage, magnification, lighting control, and the target illuminance. [Functional structure](../functional-structure.docx)
- The handle dimensions and winding layers came from the subsequent design review. The project status records the earlier design concepts, components, and print trials. [Project status](../project-status.md)
- Design reference for the smartphone mount. [Bike Phone Mount](https://vedanshblog.netlify.app/bike-phone-mount/)
