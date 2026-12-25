# Open questions

## Decisions for the project owner

| Question | Why it matters | Current assumption |
| --- | --- | --- |
| Is a six-layer any-layer build acceptable in cost? | The routing needs stacked microvias and vias in pads; a simpler build means more layers of thought, or a bigger board | six layers |
| More capacity than 15.5 mAh? | The 21.5 mAh cell misses the swelling allowance by 0.02 mm. It needs a wall 0.05 mm thicker, a cell made to order, or a supplier's figure for swelling below 8 % | 15.5 mAh, sizes US 8 to 13 (decided 2026-11-23) |
| Is "about 0.1 mA, wearer only" bright enough outdoors? | It sets a fifth of the recording budget if raised to 0.3 mA | 0.1 mA |
| Solid gold for the five contact slugs? | It is the only material found that solders, is safe on skin and survives grinding flush. It adds a few euros and a precious metal to the bill of materials | 18 kt yellow gold; 316L stainless as fallback |
| Biometric health sensors (single SKU vs two variants)? | Digital proper arteries on the palmar finger yield 5–10× cleaner optical PPG/HRV than a wrist strap or chest pendant, and the ring is the only Vade wearable worn 24/7 during sleep | **Single hardware SKU (`Vade Ring`) with software-toggleable 24/7 biometrics** (decided 2026-12-25): palmar PPG/SpO₂ (`MAX86176` / `MAXM86161`), `±0.1 °C` skin temperature (`TMP117` / `AS6221`), and 3-axis ultra-low-power accelerometer (`BMA530`) behind hardware/I²C shutdown (`~3.5–4.5 days` with 24/7 health ON, `10–14 days` in Voice + NFC only mode; US 8 uses a `22 mm` ~13 mAh cell or 4 mm island compaction, US 9–13 keep `26 mm` 15.5 mAh) |
| Licence for the scripts | Not covered by the hardware or document licences | undecided |

## To confirm from documents

| Item | Where to look |
| --- | --- |
| Cell: height of the tab joint, which the steel keeper overhangs by 1.0 mm | supplier's drawing |
| Cell: exact part codes, curvature per ring size, built-in protection, minimum order | quote from Grepow and one other supplier |
| nRF54L15 errata 100, 103 and 114 (GPIO POR/wake-on-pin): verify firmware wake-on-pin current budget | Nordic errata, revision in stock |
| Protector variant against the cell's charge voltage (4.20 or 4.35 V) and the charger's setting | ABLIC selection table, cell datasheet |
| Cell: allowed charge rate (0.5 C assumed) and temperature window | supplier's datasheet |
| Cell: is the catalogue length measured along the arc or as a chord; inner radius as supplied | supplier's drawing |

## To measure, no ring needed (development kit and breakouts)

1. Current while recording: Opus duty cycle, PDM, flash writes.
2. Whether the calibrated internal 32 kHz oscillator is good enough.
3. Light: current needed to be seen through resin.
4. Charging a 15 mAh cell at 8 mA through the power chip; fuel-gauge behaviour.
5. Gold slug soldered to an ENIG pad: joint strength before and after potting; the same in 316L.
6. Slugs and resin ground flush, then a week in artificial sweat, docked wet a few times.
7. Dock, shoe and block as printed (`print-dock-*.stl`, `print-block-*.stl`): whether each bar finds
   its contact over the 17 degrees allowed and never a service contact; the pull of the magnet on a
   piece of steel in the keeper's place, against the 0.25 N estimated. Do this first: it costs an
   afternoon and says whether magnet and keeper earn their place.
8. Contact between a 0.4 mm wire and a flush slug at a fraction of a newton: resistance, and wear of
   both after a few hundred dockings.
9. Delay between a button press and the microcontroller knowing, through the power chip's interrupt.

## To measure on a ring

1. Antenna efficiency and range, potted, on a finger.
2. Button feel through the cap, and sealing.
3. Microphone: handling noise, port sealing.
4. Heat while charging in a closed resin body.
5. Skin contact of the resin; water.

## Not designed yet

A board layout fit for fabrication (the routing in the repository proves connectivity only: see
the Board section of design.md), the dock's electronics board, its springs and the service clip (the dock's body and shoe are modelled: charging.md), the button cap, the antenna and the clearing of the
ground plane under it, firmware changes (pins, power chip
driver, light, gestures), compliance (radio, potted lithium cell).
