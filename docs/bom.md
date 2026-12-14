# Bill of materials · Smartphone otoscope

**Team 2 · V4 handle and V3 camera holder · 14 December 2026**

Quantities are for one bench prototype. Use one camera per build. The team tested the Maxpow camera and confirmed the fit of the 4 mm Guck speculum. The Vorth camera is an alternative awaiting testing.

## Purchased components

| Qty | Component | Specification | Team test status |
| ---: | --- | --- | --- |
| 1 | [Maxpow USB endoscope](https://www.amazon.de/dp/B0GCDQR382) · B0GCDQR382 | 8 mm probe on the team's unit, 5 m cable, integrated LEDs and inline controls | Functional test passed |
| 1 | [DocCheck Tools Guck disposable ear speculum](https://www.doccheckshop.de/p/100167-3-einweg-ohrtrichter-guck/) · 100167-3 | 4 mm opening, supplied in packs of 50 | Fit confirmed |

**Alternative camera** — [Vorth USB endoscope](https://www.amazon.de/dp/B0FMY9WR1H) · B0FMY9WR1H. The [product specifications](https://manualsee.com/product/endoscope-camera-with-light_115) list an 8 mm probe and 5 m cable. Check the fit, cable routing, live image and controls before substituting it for the Maxpow.

The 8 mm dimension refers to the probe body. The 4 mm dimension refers to the speculum opening. [Requirement A-07](requirements/requirements.md) still specifies a maximum camera module diameter of 5 mm. Confirm which section this limit applies to before assessing compliance.

## Printed parts

| Qty | Part | File or identifying feature |
| ---: | --- | --- |
| 1 | V4 handle sleeve | Bayonet lock and controller cradle |
| 1 | Winding core | Cable groove and camera holder seat |
| 1 | V3 camera holder, left half | Left half of the curved cable channel |
| 1 | V3 camera holder, right half | Matching right half |
| 1 | Phone mount base | [STL](../source_files/phone_holder/phone_holder_base.stl) · [SolidCraft](../source_files/phone_holder/phone_holder_base.sc) |
| 1 | Sliding jaw | [STL](../source_files/phone_holder/slider_optimized.STL) |
| 1 | Clamping knob | [STL](../source_files/phone_holder/knob.STL) |

The [phone mount folder](../source_files/phone_holder/) contains these three print files. A separate locknut appeared in an earlier design. Its use with the current mount is unconfirmed. See the [original mount design](https://vedanshblog.netlify.app/bike-phone-mount/) and [licence information](../README.md#license).

The V4 sleeve, winding core and V3 camera holder print files are pending. The [archived models](../archive/source_files/) document earlier designs.

## Smartphone and app

Use a compatible Android phone or iPhone. The [Maxpow 5 m review](https://meilleure-camera-endoscopique.fr/avis-maxpow-camera-endoscopique-5-m/) and [Vorth documentation](https://manualsee.com/product/endoscope-camera-with-light_115) both identify **UseePlus**. The team has yet to confirm the exact app used in the Maxpow test.

- **Android** · [Usee Plus on Google Play](https://play.google.com/store/apps/details?id=com.i4season.useeplus)
- **iOS** · [UseePlus on the App Store](https://apps.apple.com/de/app/useeplus/id6443842645)

Open the app and connect the camera via USB. Check the live image, LED adjustment, still capture and video recording on the bench.

## CAD references

These models describe the hardware for fit checks. Exclude them from the print queue.

- Camera head · [STEP](../source_files/camera_model/camera_head.step) · [Fusion](../source_files/camera_model/camera_head.f3d)
- Inline controller · [STEP](../source_files/camera_model/camera_operator.step) · [Fusion](../source_files/camera_model/camera_operator.f3d)
- [Project status and development log](project-status.md) · [Functional structure](functional-structure.docx)
