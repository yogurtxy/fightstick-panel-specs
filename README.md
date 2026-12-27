# Fightstick & Leverless Panel Cutout Specs (True Millimeter Reference)

Open, OEM-verified **3-layer millimeter reference dimensions** (Cutout Bore, Front Bezel / Dust Washer Keepout, Rear Locking Nut / Mounting Plate Keepout, and Panel Thickness Limits) for DIY arcade sticks, fightsticks, and all-button leverless controllers.

> **Interactive 2D CAD + Live 3-Layer Collision Validator:** Test any of these parts and layouts directly in your browser (100% local, zero signup) and export free 1:1 tiled Drill Template PDFs (with 50.0 mm & 1.00" verification squares), SendCutSend R2000 DXFs, or LightBurn 3-layer SVGs at **[panelcutlab.com](https://panelcutlab.com/)**.

---

## Why 3-Layer Clearances Matter

Most static PDF templates only draw the **through-hole bore** (e.g., Ø24.0 mm or Ø30.0 mm). Real-world DIY builds fail on the other two layers:

1. **Front Layer (Bezel / Dust Washer):** Sanwa JLF 38 mm dust washers or Korean 45 mm oversized washers can overlap nearby button bezels on tight layouts.
2. **Cut Layer (Bore + Material Clearance):** Translucent polycarbonate buttons (**Sanwa OBSC**) are stiffer and slightly wider than solid ABS (**OBSF**); powder-coated steel adds ~0.15 mm per wall (~0.30 mm total bore reduction).
3. **Rear Layer (Locking Nuts & Mounting Plates):**
   - **Sanwa OBSN-30** ribbed locking nuts measure **Ø37.0 mm OD** — overlapping on standard Vewlix (~35.47–36.0 mm) and Sega 2P (~35.93–36.62 mm) button spacing.
   - **Sanwa OBSN-24** locking nuts measure **Ø29.8 mm OD** — overlapping on compact **28.7–29.0 mm** leverless action clusters.
   - **Panel Thickness Limits:** Snap-in tabs fail above **3.2 mm**; Neutrik NAUSB-W D-series flanges max out at **4.0 mm**; full-collar Korean levers fit **1.5–12.0 mm** directly before needing a rear recess.

---

## Master Hardware Reference Table (21 Verified Variants)

Machine-readable versions: [`data/hardware-cutouts.csv`](./data/hardware-cutouts.csv) · [`data/hardware-cutouts.json`](./data/hardware-cutouts.json)

| Component | Nominal Bore | Rec. Cutout Bore | Front Keepout | Rear Keepout (Nut / Plate) | Panel Thickness |
|---|---:|---:|---:|---:|---|
| **Sanwa Denshi** OBSF-30 Solid Snap-in | Ø30.0 mm | Ø30.10 mm | Ø33.2 mm | Ø32.0 mm | 1.0–3.2 mm |
| **Sanwa Denshi** Clear / Translucent (OBSC-30) | Ø30.0 mm | Ø30.25 mm | Ø33.4 mm | Ø32.2 mm | 1.2–3.0 mm |
| **Sanwa Denshi** OBSF-24 Solid Snap-in | Ø24.0 mm | Ø24.10 mm | Ø27.0 mm | Ø26.0 mm | 1.0–3.2 mm |
| **Sanwa Denshi** Clear / Translucent (OBSC-24) | Ø24.0 mm | Ø24.25 mm | Ø27.2 mm | Ø26.2 mm | 1.2–3.0 mm |
| **Sanwa Denshi** OBSN-30 Screw-in | Ø30.0 mm | Ø30.15 mm | Ø34.0 mm | Ø37.0 mm | 1.0–8.0 mm |
| **Sanwa Denshi** OBSN-24 Screw-in | Ø24.0 mm | Ø24.15 mm | Ø27.2 mm | Ø29.8 mm | 1.0–8.0 mm |
| **Seimitsu** PS-14-G 30mm Snap-in | Ø30.0 mm | Ø30.10 mm | Ø33.5 mm | Ø32.0 mm | 1.2–3.2 mm |
| **Seimitsu** PS-14-KN 30mm Screw-in | Ø30.0 mm | Ø30.15 mm | Ø34.5 mm | Ø36.8 mm | 1.0–7.5 mm |
| **Seimitsu** PS-14-D 24mm Snap-in | Ø24.0 mm | Ø24.10 mm | Ø27.0 mm | Ø26.0 mm | 1.2–3.2 mm |
| **Seimitsu** PS-14-DN-K 24mm Screw-in | Ø24.0 mm | Ø24.15 mm | Ø27.5 mm | Ø29.6 mm | 1.0–7.5 mm |
| **Samducksa / Crown** SDB-202 30mm Screw-in | Ø30.0 mm | Ø30.15 mm | Ø34.2 mm | Ø36.6 mm | 1.0–9.5 mm |
| **Samducksa / Crown** SDB-202 24mm Screw-in | Ø24.0 mm | Ø24.15 mm | Ø27.3 mm | Ø29.5 mm | 1.0–9.5 mm |
| **Industrias Lorenzo (IL) / Happ** IL / Happ 28mm Long-Stem Screw-in | Ø28.0 mm | Ø28.20 mm | Ø33.4 mm | Ø37.5 mm | 1.5–19.0 mm |
| **Sanwa Denshi** JLF 38mm Dust Washer + JLF-P1 Flat Plate | Ø24.0 mm | Ø24.00 mm | Ø38.0 mm | 53.0 × 95.0 mm | 1.2–6.0 mm |
| **Sanwa Denshi** JLF Oversized 45mm Dust Washer (35mm Collar Retrofit) | Ø24.0 mm | Ø24.00 mm | Ø45.0 mm | 53.0 × 95.0 mm | 1.2–6.0 mm |
| **Seimitsu** LS-32 w/ SS Stepped S-Plate (Recommended) | Ø24.0 mm | Ø24.00 mm | Ø38.0 mm | 65.0 × 95.0 mm | 1.0–4.5 mm |
| **Seimitsu** LS-32 w/ SE Flat Plate (Thin Metal Only) | Ø24.0 mm | Ø24.00 mm | Ø38.0 mm | 58.0 × 96.0 mm | 1.0–2.5 mm |
| **Myoungshin Fanta / Samducksa** Full-Collar Korean Lever (35.0mm Bore) | Ø35.0 mm | Ø35.20 mm | Ø45.0 mm | 65.0 × 97.0 mm | 1.5–12.0 mm |
| **Myoungshin Fanta / Samducksa** Low-Collar Crown 309MJ (24.0mm JLF Bore) | Ø24.0 mm | Ø24.00 mm | Ø38.0 mm | 53.0 × 95.0 mm | 1.2–6.0 mm |
| **Neutrik** Standard D-Type (Ø24mm + Diagonal Ø3.2mm M3) | Ø24.0 mm | Ø24.20 mm | 26.0 × 31.0 mm | 26.0 × 31.0 mm | 1.0–4.0 mm |
| **Brook / OpenStick GP2040-CE** 88×37mm M3 Standoff Pattern (4×Ø3.2mm) | Ø3.2 mm | Ø3.20 mm | — | 96.3 × 45.3 mm | Any (standoff / chassis) |

*Specs last verified: **2026-12-26**.*

---

## Calibrated Layout Templates & Coordinates

Full millimeter `(X, Y)` center coordinates for every preset are documented in [`data/preset-coordinates.md`](./data/preset-coordinates.md).

| Layout Template | Key Geometry | Interactive CAD & 1:1 Drill PDF |
|---|---|---|
| **Taito Vewlix (8-Button)** | Slagcoin 1:1: 59.0 mm lever-to-1K, 66.0 mm lever-to-1P, 35.47 mm diagonal, 36.0 mm horizontal pitch | [panelcutlab.com/fightstick/vewlix/](https://panelcutlab.com/fightstick/vewlix/) |
| **Noir-Style Direct Slant (8-Button)** | Curved Direct Slant ergonomic arc with 80.0 mm extended lever separation | [panelcutlab.com/fightstick/noir/](https://panelcutlab.com/fightstick/noir/) |
| **Sega Astro City 2P (8-Button)** | Slagcoin 1:1: 63.0 mm lever offset, non-slanted 39.0 mm vertical rows, +20.0 mm 1P-to-2P rise | [panelcutlab.com/fightstick/sega-2p/](https://panelcutlab.com/fightstick/sega-2p/) |
| **Leverless (12-Btn & SF6 15-Btn)** | 24 mm movement/action (28.7–29.0 mm column pitch, 31.5–32.0 mm row pitch) + 30 mm thumb jump | [panelcutlab.com/fightstick/leverless/](https://panelcutlab.com/fightstick/leverless/) |
| **Korean Lever 35 mm Full-Collar** | True Ø35.20 mm collar bore, 43.0 × 73.5 mm bolt pitch (vs JLF 40.0 × 85.0 mm), 45 mm washer clearance | [panelcutlab.com/fightstick/korean-lever-35mm/](https://panelcutlab.com/fightstick/korean-lever-35mm/) |
| **Free 1:1 Printable Drill PDF** | A4 & US Letter tiled templates with `/PrintScaling /None`, crosshairs & 50.0 mm / 1.00" check boxes | [panelcutlab.com/fightstick/drill-template-pdf/](https://panelcutlab.com/fightstick/drill-template-pdf/) |
| **Sanwa / Seimitsu Cutout Specs** | Complete 3-layer tolerance reference for OBSF, OBSC, OBSN, PS-14-G/KN, JLF-P1 & Neutrik | [panelcutlab.com/specs/sanwa-cutout-svg/](https://panelcutlab.com/specs/sanwa-cutout-svg/) |

---

## Material Thickness, Fillet & Kerf Notes

| Material | Default & Common Thicknesses | Min Fillet Rules | Key Fabrication Note |
|---|---|---|---|
| **Cast Acrylic (Plexiglass)** | 3.0 mm (2.0mm, 3.0mm, 4.5mm, 5.0mm, 6.0mm) | Outer R≥2.0mm / Inner R≥2.0mm | Countersunk screws prohibited on acrylic: conical screw heads create radial wedge stress that cracks mounting holes. Always use pan-head or button-head M4 screws with nylon washers. |
| **Aluminum (5052 / 6061)** | 2.0 mm (1.5mm, 2.0mm, 2.5mm, 3.0mm) | Outer R≥1.5mm / Inner R≥1.0mm | 1.5mm–3.0mm 5052/6061 aluminum is the ideal thickness range for Japanese Snap-in pushbuttons (Sanwa OBSF / Seimitsu PS-14-G). |
| **Cold-Rolled Steel** | 1.5 mm (1.2mm, 1.5mm, 2.0mm) | Outer R≥1.0mm / Inner R≥1.0mm | 1.5mm–2.0mm cold-rolled steel matches authentic Japanese arcade candy cabinet control panels (Vewlix / Astro City) with zero flex. |
| **MDF / Hardwood / Plywood** | 12.0 mm (6.0mm, 9.0mm, 12.0mm, 15.0mm, 18.0mm) | Outer R≥2.0mm / Inner R≥1.5mm | Thick wood panels (>= 10mm) exceed both Snap-in clips and Japanese Screw-in thread depth (max ~8mm). Use IL/Happ 28mm long-stem pushbuttons or rout a rear pocket. |
| **FR4 Fiberglass / Carbon Fiber** | 2.0 mm (1.6mm, 2.0mm, 3.0mm) | Outer R≥1.5mm / Inner R≥1.0mm | 1.6mm–2.0mm matte-black FR4 is a rigid, budget-friendly option for CNC/PCB-fabbed leverless top panels compatible with both Snap-in and Screw-in buttons. |

- **SendCutSend / CNC / Commercial Laser Shops:** Export **0.00 mm kerf** (true finished geometry on a single `Layer 0`, AutoCAD R2000 DXF) because commercial CAM compensates kerf automatically.
- **Home Diode / CO2 Lasers (LightBurn):** Measure kerf on scrap acrylic first (typically `0.12–0.20 mm` total), or use LightBurn's built-in *Kerf Offset* per cut layer.

---

## Primary Sources & Credits

Dimensions are compiled from publicly available manufacturer drawings and established FGC community references:
- **Sanwa Denshi** — OBSF / OBSC / OBSN pushbutton & JLF-P1 (`40.0 × 85.0 mm` standard pitch) datasheets
- **Seimitsu** — PS-14-G / PS-14-D (snap-in), PS-14-KN / PS-14-DN-K (screw-in), and LS-32 / SS-plate drawings
- **Samducksa / Crown** — SDB-202 MX screw-in & Korean lever specifications
- **Neutrik** — NAUSB-W D-series feedthrough datasheet (`4.0 mm / 0.16"` max panel thickness)
- **Slagcoin** — 1:1 Japanese arcade cabinet layout references (Taito Vewlix, Sega 2P)
- **Brook & OpenStick GP2040-CE** — Standard `88.0 × 37.0 mm` M3 PCB mounting pattern

> **Pre-Cut Verification Reminder:** Hardware manufacturing tolerances and laser kerf vary by batch and shop. Always print a 1:1 test template at **100% (Actual Size)**, measure the calibration square with calipers, and verify contours in your fabricator's preview before cutting material.

## Contributing

Found a datasheet update or want a commercial enclosure / niche button added? Open an Issue or Pull Request here, or submit directly via the **Request Missing Part** button on [panelcutlab.com](https://panelcutlab.com/).

## License

Released under the [MIT License](./LICENSE).
