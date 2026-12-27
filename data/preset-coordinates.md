# Calibrated Arcade Stick & Leverless Layout Coordinates (mm)

Origin `(0.00, 0.00)` is the geometric center of the panel (`+X` right, `+Y` up).
Open any layout interactively (with live 3-layer rear-nut collision checks and free 1:1 printable drill PDFs) at [PanelCutLab](https://panelcutlab.com/).

## Taito Vewlix (8-Button)
- **Panel Size:** `340.0 × 200.0 mm` (Corner radius `R4.0 mm`)
- **Interactive CAD & 1:1 Drill PDF:** [https://panelcutlab.com/fightstick/vewlix/](https://panelcutlab.com/fightstick/vewlix/)
- **Reference Note:** Button centers calibrated to classic Slagcoin 1:1 Taito Vewlix cabinet measurements (59.0mm lever-to-1K, 66.0mm lever-to-1P, 35.47mm 1K-2K diagonal, 36.0mm column pitch, 38.0-39.0mm row height). Enclosure outline is a generic 340x200mm reference; retail sticks (e.g., Mad Catz TE, Hori RAP V) may vary by 3-6mm in lever offset.

| Instance | Label | Default Component | Center X (mm) | Center Y (mm) |
|---|---|---|---:|---:|
| `lever_main` | JLF Lever | `sanwa-jlf` | -84.00 | 0.00 |
| `btn_p1` | 1P (LP) | `sanwa-obsf-30` | -18.00 | 10.00 |
| `btn_p2` | 2P (MP) | `sanwa-obsf-30` | 15.00 | 24.00 |
| `btn_p3` | 3P (HP) | `sanwa-obsf-30` | 51.00 | 24.00 |
| `btn_p4` | 4P | `sanwa-obsf-30` | 87.00 | 24.00 |
| `btn_k1` | 1K (LK) | `sanwa-obsf-30` | -25.00 | -28.00 |
| `btn_k2` | 2K (MK) | `sanwa-obsf-30` | 8.00 | -15.00 |
| `btn_k3` | 3K (HK) | `sanwa-obsf-30` | 44.00 | -15.00 |
| `btn_k4` | 4K | `sanwa-obsf-30` | 80.00 | -15.00 |

## Noir-Style Ergonomic Arc (8-Button Direct Slant)
- **Panel Size:** `340.0 × 200.0 mm` (Corner radius `R4.0 mm`)
- **Interactive CAD & 1:1 Drill PDF:** [https://panelcutlab.com/fightstick/noir/](https://panelcutlab.com/fightstick/noir/)
- **Reference Note:** Noir-style ergonomic arc calibrated to Slagcoin Direct Slant geometry (31.25/35.0/35.0mm column steps, 36.0mm vertical row pitch) paired with extended 80.0mm lever separation. Not an OEM Bandai Namco/Hori CAD drawing; print the free 1:1 drill PDF to verify fit before cutting commercial replacement panels.

| Instance | Label | Default Component | Center X (mm) | Center Y (mm) |
|---|---|---|---:|---:|
| `lever_main` | JLF Lever | `sanwa-jlf` | -90.00 | -8.00 |
| `btn_p1` | 1P (LP) | `sanwa-obsf-30` | -10.00 | 10.00 |
| `btn_p2` | 2P (MP) | `sanwa-obsf-30` | 21.25 | 28.00 |
| `btn_p3` | 3P (HP) | `sanwa-obsf-30` | 56.25 | 19.00 |
| `btn_p4` | 4P | `sanwa-obsf-30` | 91.25 | 10.00 |
| `btn_k1` | 1K (LK) | `sanwa-obsf-30` | -10.00 | -26.00 |
| `btn_k2` | 2K (MK) | `sanwa-obsf-30` | 21.25 | -8.00 |
| `btn_k3` | 3K (HK) | `sanwa-obsf-30` | 56.25 | -17.00 |
| `btn_k4` | 4K | `sanwa-obsf-30` | 91.25 | -26.00 |

## Sega Astro City 2P (8-Button Candy Cab)
- **Panel Size:** `340.0 × 200.0 mm` (Corner radius `R3.0 mm`)
- **Interactive CAD & 1:1 Drill PDF:** [https://panelcutlab.com/fightstick/sega-2p/](https://panelcutlab.com/fightstick/sega-2p/)
- **Reference Note:** Button centers calibrated to classic Slagcoin 1:1 Sega Astro City / Blast City Player 2 measurements (63.0mm lever-to-Col-1, non-slanted 39.0mm vertical rows, +20.0mm 1P-to-2P rise, 36.0mm center pitch, -9.0mm pinky drop). Enclosure outline is a generic 340x200mm reference.

| Instance | Label | Default Component | Center X (mm) | Center Y (mm) |
|---|---|---|---:|---:|
| `lever_main` | JLF Lever | `sanwa-jlf` | -82.00 | -8.00 |
| `btn_p1` | 1P (LP) | `sanwa-obsf-30` | -19.00 | 11.00 |
| `btn_p2` | 2P (MP) | `sanwa-obsf-30` | 11.50 | 31.00 |
| `btn_p3` | 3P (HP) | `sanwa-obsf-30` | 47.50 | 31.00 |
| `btn_p4` | 4P | `sanwa-obsf-30` | 83.00 | 22.00 |
| `btn_k1` | 1K (LK) | `sanwa-obsf-30` | -19.00 | -28.00 |
| `btn_k2` | 2K (MK) | `sanwa-obsf-30` | 11.50 | -8.00 |
| `btn_k3` | 3K (HK) | `sanwa-obsf-30` | 47.50 | -8.00 |
| `btn_k4` | 4K | `sanwa-obsf-30` | 83.00 | -17.00 |

## Leverless 12-Button (24mm + 30mm Jump)
- **Panel Size:** `300.0 × 180.0 mm` (Corner radius `R4.0 mm`)
- **Interactive CAD & 1:1 Drill PDF:** [https://panelcutlab.com/fightstick/leverless/](https://panelcutlab.com/fightstick/leverless/)
- **Reference Note:** Button centers calibrated to standard community 24mm/30mm all-button spacing (29.0mm horizontal pitch on Left/Down and action columns, 31.5-32.0mm row pitch, 35.1mm Right-to-1P gap). Print the free 1:1 drill PDF to verify hand ergonomics and retail case compatibility before cutting.

| Instance | Label | Default Component | Center X (mm) | Center Y (mm) |
|---|---|---|---:|---:|
| `dir_left` | Left | `sanwa-obsf-24` | -87.50 | 24.00 |
| `dir_down` | Down | `sanwa-obsf-24` | -58.50 | 24.00 |
| `dir_right` | Right | `sanwa-obsf-24` | -32.00 | 12.50 |
| `dir_up_jump` | Up (Jump) | `sanwa-obsf-30` | -14.50 | -40.50 |
| `btn_p1` | 1P (LP) | `sanwa-obsf-24` | 3.10 | 24.00 |
| `btn_p2` | 2P (MP) | `sanwa-obsf-24` | 29.60 | 35.50 |
| `btn_p3` | 3P (HP) | `sanwa-obsf-24` | 58.60 | 35.50 |
| `btn_p4` | 4P | `sanwa-obsf-24` | 87.60 | 35.50 |
| `btn_k1` | 1K (LK) | `sanwa-obsf-24` | -2.50 | -7.00 |
| `btn_k2` | 2K (MK) | `sanwa-obsf-24` | 24.00 | 4.00 |
| `btn_k3` | 3K (HK) | `sanwa-obsf-24` | 53.00 | 4.00 |
| `btn_k4` | 4K | `sanwa-obsf-24` | 82.00 | 4.00 |

## SF6 Extended 15-Button (+3 DI / Parry Aux)
- **Panel Size:** `320.0 × 195.0 mm` (Corner radius `R4.0 mm`)
- **Interactive CAD & 1:1 Drill PDF:** [https://panelcutlab.com/fightstick/leverless/](https://panelcutlab.com/fightstick/leverless/)
- **Reference Note:** Built on the calibrated 12-button 24mm/30mm all-button spacing reference with 3 customizable auxiliary 24mm placements (L3 Parry, R3 Drive Impact, left-hand Aux). No single OEM standard exists for 15-button layouts; adjust aux coordinates and test with a 1:1 paper printout before cutting.

| Instance | Label | Default Component | Center X (mm) | Center Y (mm) |
|---|---|---|---:|---:|
| `dir_left` | Left | `sanwa-obsf-24` | -87.50 | 18.00 |
| `dir_down` | Down | `sanwa-obsf-24` | -58.50 | 18.00 |
| `dir_right` | Right | `sanwa-obsf-24` | -32.00 | 6.50 |
| `dir_up_jump` | Up (Jump) | `sanwa-obsf-30` | -14.50 | -46.50 |
| `btn_p1` | LP | `sanwa-obsf-24` | 3.10 | 18.00 |
| `btn_p2` | MP | `sanwa-obsf-24` | 29.60 | 29.50 |
| `btn_p3` | HP | `sanwa-obsf-24` | 58.60 | 29.50 |
| `btn_p4` | 3P | `sanwa-obsf-24` | 87.60 | 29.50 |
| `btn_k1` | LK | `sanwa-obsf-24` | -2.50 | -13.00 |
| `btn_k2` | MK | `sanwa-obsf-24` | 24.00 | -2.00 |
| `btn_k3` | HK | `sanwa-obsf-24` | 53.00 | -2.00 |
| `btn_k4` | 3K | `sanwa-obsf-24` | 82.00 | -2.00 |
| `aux_parry` | Parry (L3) | `sanwa-obsf-24` | 29.60 | 61.00 |
| `aux_di` | DI (R3) | `sanwa-obsf-24` | 20.50 | -45.00 |
| `aux_macro` | Aux (TP) | `sanwa-obsf-24` | -58.50 | 50.00 |

## Korean Lever 35mm Full-Collar + Crown 202 Noir
- **Panel Size:** `350.0 × 210.0 mm` (Corner radius `R4.0 mm`)
- **Interactive CAD & 1:1 Drill PDF:** [https://panelcutlab.com/fightstick/korean-lever-35mm/](https://panelcutlab.com/fightstick/korean-lever-35mm/)
- **Reference Note:** Standard 35.0mm full-collar Korean lever cutout (43.0x73.5mm bolt pattern) paired with a custom relaxed 37.3-37.7mm Noir-inspired button curve engineered to clear 36.6mm Crown SDB-202 screw-in locking nuts.

| Instance | Label | Default Component | Center X (mm) | Center Y (mm) |
|---|---|---|---:|---:|
| `lever_kr` | Korean 35mm | `korean-lever` | -92.00 | -2.00 |
| `btn_p1` | 1 (LP) | `crown-sdb-202-30` | -10.00 | 4.00 |
| `btn_p2` | 2 (RP) | `crown-sdb-202-30` | 25.50 | 16.00 |
| `btn_p3` | 1+2 | `crown-sdb-202-30` | 63.00 | 12.00 |
| `btn_p4` | Rage | `crown-sdb-202-30` | 98.50 | 0.50 |
| `btn_k1` | 3 (LK) | `crown-sdb-202-30` | -15.50 | -33.20 |
| `btn_k2` | 4 (RK) | `crown-sdb-202-30` | 20.00 | -21.20 |
| `btn_k3` | 3+4 | `crown-sdb-202-30` | 57.50 | -25.20 |
| `btn_k4` | Heat | `crown-sdb-202-30` | 93.00 | -36.70 |
