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

Keep the [seven SolidCraft files](../source_files/final/solidcraft/) together and open `Smartphone_Otoscope.sc`. The assembly links six designs. The camera mount contains two bodies with separate print files. Print one of each row below. STL dimensions are in millimetres.

| Qty | Part | Files |
| ---: | --- | --- |
| 1 | V4 grip sleeve | [SolidCraft](../source_files/final/solidcraft/Grip_Sleeve.sc) · [STEP](../source_files/final/step/Grip_Sleeve.step) · [STL](../source_files/final/stl/Grip_Sleeve.stl) |
| 1 | Cable spool | [SolidCraft](../source_files/final/solidcraft/Cable_Spool.sc) · [STEP](../source_files/final/step/Cable_Spool.step) · [STL](../source_files/final/stl/Cable_Spool.stl) |
| 1 | V3 camera mount, left | [SolidCraft](../source_files/final/solidcraft/Camera_Mount.sc) · [STEP](../source_files/final/step/Camera_Mount_Left.step) · [STL](../source_files/final/stl/Camera_Mount_Left.stl) |
| 1 | V3 camera mount, right | [SolidCraft](../source_files/final/solidcraft/Camera_Mount.sc) · [STEP](../source_files/final/step/Camera_Mount_Right.step) · [STL](../source_files/final/stl/Camera_Mount_Right.stl) |
| 1 | Phone clamp base | [SolidCraft](../source_files/final/solidcraft/Phone_Clamp_Base.sc) · [STEP](../source_files/final/step/Phone_Clamp_Base.step) · [STL](../source_files/final/stl/Phone_Clamp_Base.stl) |
| 1 | Sliding jaw | [SolidCraft](../source_files/final/solidcraft/Sliding_Jaw.sc) · [STEP](../source_files/final/step/Sliding_Jaw.step) · [STL](../source_files/final/stl/Sliding_Jaw.stl) |
| 1 | Adjustment knob | [SolidCraft](../source_files/final/solidcraft/Adjustment_Knob.sc) · [STEP](../source_files/final/step/Adjustment_Knob.step) · [STL](../source_files/final/stl/Adjustment_Knob.stl) |

**Assembly for reference** · [SolidCraft](../source_files/final/solidcraft/Smartphone_Otoscope.sc) · [STEP](../source_files/final/step/Smartphone_Otoscope.step) · [STL](../source_files/final/stl/Smartphone_Otoscope.stl)

The cable spool is fixed. Five rigid joints locate the sleeve, camera mount and clamp base on the spool, and the sliding jaw and knob on the base. SolidCraft found no solid overlaps in this position. The model does not simulate clamp travel or bayonet rotation. The assembly STL is for viewing only.

The clamp base, sliding jaw and knob are based on [Vedansh Goenka’s phone mount](https://vedanshblog.netlify.app/bike-phone-mount/) under [CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/). See the [earlier clamp files](../source_files/phone_holder/) and [project licence information](../README.md#license).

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
