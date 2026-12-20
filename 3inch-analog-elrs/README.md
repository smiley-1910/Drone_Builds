# 3 inch analog ELRS FPV build plan

Dec 20, 2026 · Living version: [Claude doc](https://claude.ai/artifact/1V8B49jj6YxDShEUPzVktx)

## Recommended direction

Build a **3 inch open-prop freestyle quad on 4S**, built light and racy: an AIO flight controller, 1404 motors around 4500 KV, an analog VTX and a separate ELRS receiver, flown on 4S 450–550 mAh packs. With the quoted parts expect about 140 g dry and 200–210 g ready to fly on a 4S 550, still under 250 g and less than a third of a typical 6S 5 inch. Your 6S 5 inch carries a lot of momentum and hangs in the air; a light 3 inch has almost none, so it changes direction instantly, stops short and feels twitchy and snappy instead. Keeping it light is what makes the difference, so skip heavy cam cages and big packs. A 2.5 inch toothpick on 3S would feel even lighter but is much less durable.

Prices are in AUD, GST included, from Australian stores (Phaser FPV, BuzzFPV, FPV Faster) checked on 20 Dec 2026. Several parts were sold out when checked, so treat them as a budget guide, not quotes.

## Parts list (the quad)

| Part | Pick | Alternatives | Approx. cost (AUD) |
| --- | --- | --- | --- |
| Frame | Light 3" freestyle/race frame, about 25–35 g (e.g. RateTech S30 budget version) | FPVCycle TP3 or AOS T3 for a lighter toothpick-style build | A$50–80 |
| Flight controller + ESC (AIO) | SpeedyBee F405 AIO 40A Bluejay, 25.5mm (A$156 at Phaser, A$170 at FPV Faster, both sold out) | SpeedyBee F405 Mini 35A 20x20 stack (A$120 at BuzzFPV, sold out); GEP-TAKER G4 45A AIO | A$110–170 |
| Motors (x4) | 1404 around 4500 KV for 4S (e.g. BetaFPV 1404 4500KV, RCinpower AOS Supernova 1404 at about A$29 each) | iFlight XING2 1404 (A$29 each), SpeedyBee 1404 4500KV | A$100–140 for four |
| Props | Gemfan Hurricane 3020 tri-blade (buy several sets) | HQProp T3x3x3; bi-blades for a racier feel | A$5–8 per set |
| Camera (analog) | RunCam Phoenix 2 SE, 19mm (A$39.95 at Phaser, sold out) | Caddx Ratel 2, Foxeer Razer Micro | A$35–45 |
| VTX (analog) | 20x20 analog VTX, 25–600 mW or more, with pit mode and SmartAudio/IRC Tramp so you can change power from the OSD (e.g. Rush Tank Mini, TBS Unify Pro32 Nano, JHEMCU 600 mW) | Foxeer Reaper | A$30–60 |
| VTX antenna | Foxeer Lollipop 4 Plus, RHCP, connector to match the VTX | Rush Cherry | A$15–20 |
| ELRS receiver | Radiomaster RP1 or RP2 (2.4 GHz) | Happymodel EP2, BetaFPV Lite; or an AIO with built-in ELRS to save weight | A$20–30 |
| Batteries | 4S 450–550 mAh LiPo, XT30 (get 4–6) | 4S 650 if you want longer flights and don’t mind extra weight | A$20–28 each |
| Hardware | M2 screws and nuts, soft-mount grommets, 28AWG wire, heatshrink, battery strap, zip ties, Kapton tape, low-ESR capacitor (usually included with AIO) |  | A$15–25 |

**Quad subtotal:** roughly A$460–620 including 4 batteries. If you already run ELRS and analog on your 5 inch, your radio, goggles and charger carry over and this is the whole cost.

## Quote 1: Australian retailers (in stock, 20 Dec 2026)

Live prices and stock from each store’s site. Several first-choice parts (SpeedyBee AIO, Phoenix 2 SE) are sold out everywhere in Australia, so this quote swaps in in-stock equivalents. No single store had everything, so it splits across three.

| Part | Item | Store | Qty | Price (AUD) |
| --- | --- | --- | --- | --- |
| Frame | FlyFishRC Volador VX3 O4 Pro (20x20 and 25.5 mounts, 68 g) | FPV Faster | 1 | 44.49 |
| AIO FC + ESC | Flywoo GOKU GN745 40A AIO, 25.5x25.5 | BuzzFPV | 1 | 119.95 |
| Motors | iFlight XING2 1404 4600KV | FPV Faster | 4 × 22.99 | 91.96 |
| Props | Gemfan Hurricane 3020-3, 1.5 mm (set of 4) | FPV Faster | 5 × 3.49 | 17.45 |
| Camera | RunCam Phoenix 2 SP V3 | BuzzFPV | 1 | 38.45 |
| VTX | TBS Unify Pro32 Nano 5G8 V1.1 (25 mW–1 W) | Phaser FPV | 1 | 56.99 |
| VTX antenna | Foxeer 5.8G Micro Lollipop (check connector matches U.FL on the VTX) | BuzzFPV | 1 | 30.86 |
| ELRS receiver | RadioMaster RP1 V2 | FPV Faster | 1 | 31.99 |
| Batteries | GNB 550 mAh 4S 90C XT30 | Phaser FPV | 4 × 18.95 | 75.80 |
| **Total** |  |  |  | **A$507.94 + shipping** |

Add about A$10–15 shipping per store (LiPos ship as dangerous goods) and A$10–15 for screws, wire and heatshrink if you don’t have spares. Swap-ins if stock changes: Caddx Ratel 2 (Phaser A$49.95) for the camera, CNHL Ministar 650 4S (FPV Faster A$21.49) for batteries, T-Hobby F1404 4600KV (Phaser A$29.95) for motors.

### Single store option: FPV Faster (in stock, 20 Dec 2026)

FPV Faster is the only one of the three that stocks every part. Its only small analog VTX in stock is a heavier 2.5 W unit, so the build gains about 20 g.

| Part | Item | Qty | Price (AUD) |
| --- | --- | --- | --- |
| Frame | FlyFishRC Volador VX3 O4 Pro | 1 | 44.49 |
| AIO FC + ESC | GEPRC TAKER G4 45A 8-bit AIO, 25.5x25.5, 2–6S, 9 g | 1 | 89.99 |
| Motors | iFlight XING2 1404 4600KV | 4 × 22.99 | 91.96 |
| Props | Gemfan Hurricane 3020-3, 1.5 mm (set of 4) | 5 × 3.49 | 17.45 |
| Camera | Caddx Ratel 2 Micro | 1 | 49.49 |
| VTX | GEPRC MATEN 2.5W VTX PRO (20x20, MMCX, 17 g) | 1 | 117.99 |
| VTX antenna | iFlight Albatross V2 90 mm RHCP SMA + MMCX to SMA adapter | 1 + 1 | 13.48 |
| ELRS receiver | RadioMaster RP1 V2 | 1 | 31.99 |
| Batteries | CNHL Ministar 650 mAh 4S XT30 | 4 × 21.49 | 85.96 |
| **Total** |  |  | **A$542.80 + one shipping** |

**Better value, two stores:** buy everything from FPV Faster except the VTX. Get the tiny TBS Unify Pro32 Nano from Phaser FPV (A$56.99) and a FlyFishRC Osprey 40 mm U.FL RHCP antenna from FPV Faster (A$16.99). That comes to **A$485.31** across two parcels, and it’s lighter and easier to mount. A 20x20 VTX can’t stack on the 25.5 AIO in the VX3, but the Nano just tapes in.

## Quote 2: AliExpress (prices shown in AUD, 20 Dec 2026)

Same parts where possible, picked from listings with solid sales and ratings, at the normal price, not the new-shopper price. Shipping and GST are confirmed at checkout. LiPos usually can’t ship from AliExpress to Australia, so batteries come from a local store.

| Part | Item | Qty | Price (AUD) |
| --- | --- | --- | --- |
| Frame | FlyFishRC Volador VX3 O4 (5★, 55 sold) | 1 | 51.99 |
| AIO FC + ESC | SpeedyBee F405 AIO 40A Bluejay 25.5x25.5 (103 sold) | 1 | 112.69 |
| Motors | iFlight XING2 1404 4600KV (free shipping) | 4 × 27.59 | 110.36 |
| Props | Gemfan Hurricane 3020 3-blade, 10 pairs | 1 | 10.89 |
| Camera | RunCam Phoenix 2 SE V2 | 1 | 30.99 |
| VTX | TBS Unify Pro32 Nano (4.9★, 149 sold, free shipping) | 1 | 60.99 |
| VTX antenna | Foxeer Lollipop 4 Plus (5★, free shipping) | 1 | 20.99 |
| ELRS receiver | RadioMaster RP1/RP2 (123 sold) | 1 | 30.79 |
| Batteries | GNB 550 mAh 4S, bought locally from Phaser FPV | 4 × 18.95 | 75.80 |
| **Total** |  |  | **A$505.49 + any shipping** |

**Verdict:** at normal prices AliExpress saves almost nothing on this build, and you wait 1–3 weeks with harder returns. It only wins with new-shopper deals or cheaper alternatives: a clone APEX Mini 3 frame (about A$30), the SpeedyBee AIO at about A$97 and XING2 motors at about A$21 each bring it to roughly A$430. Buying locally gets you the parts this week and an easy warranty.

**Weight check:** the VX3 is a sturdy 68 g frame. If you want it lighter and snappier still, look at a lighter 3 inch frame (around 35–45 g) and it will lose about 25 g.

## Build order

1. Flash and check the AIO first on the bench over USB (Betaflight Configurator, or the SpeedyBee app over Bluetooth). Note the firmware target.
2. Assemble the frame. Sand carbon edges and use blue threadlocker on motor screws.
3. Mount motors, route wires inward along the arms, trim and solder to the ESC pads. Solder the XT30 lead and capacitor.
4. Power through a smoke stopper and check for shorts with a multimeter before any battery.
5. Solder the ELRS receiver to a free UART (TX to RX, RX to TX, 5V, GND). Flash it to the same ELRS version as your radio module and set a binding phrase.
6. Solder the camera and VTX (video in, power, SmartAudio/Tramp to a UART). Never power the VTX without an antenna.
7. Betaflight setup: receiver as Serial/CRSF, motor direction and order, enable bidirectional DShot and RPM filtering, set up OSD, VTX table, arm switch, beeper and flight modes.
8. Props off for all bench tests. Props on only for the first hover outdoors.

## Legal and safety notes (Australia)

- **CASA registration:** recreational flyers don’t need to register the drone or hold a licence or accreditation. The usual CASA safety rules still apply (stay under 120 m, at least 30 m from people, never over people, clear of airports), and you should check a CASA-verified drone safety app before flying.
- **CASA FPV:** you must keep the drone within your own visual line of sight. Flying in goggles outdoors means either flying as a member of a model aircraft association approved for FPV (such as MAAA, at its approved fields and under its FPV rules) or holding a CASA approval. Indoors in a building it can’t leave, FPV needs no approval. You will already know this from your 5 inch.
- **Coming change:** CASA has proposed assisted visual line of sight (AVLOS), which would let recreational pilots fly FPV with a visual observer beside them. Consultation closes 22 January 2027 and CASA expects it to start in the first half of 2027. It is not in force yet.
- **ACMA video power:** analog 5.8 GHz video falls under the LIPD class licence’s “all other transmitters” limit of 25 mW EIRP in 5725–5850 MHz. You hold an amateur licence, so higher power is available under its conditions (callsign ID, licensed band segment). Around 200–400 mW is plenty for a 3 inch, and lower power keeps the VTX cooler.
- **ACMA control link:** 2.4 GHz ELRS is a frequency-hopping system and falls well within the LIPD class licence limits for that band.
- **Local rules:** Brisbane and Queensland parks can have their own council or national park restrictions, so check before flying somewhere new.

## Open questions

- Rough budget for the 3 inch?
- Are you comfortable soldering, or would you prefer a pre-built analog ELRS BNF you can upgrade?

Radio, goggles and charger: reuse the ones from the 5 inch (confirmed compatible).

## Sources

- [CubeFPV 3 inch build blueprint](https://cubefpv.com/home/resources/build-blueprints/build-blueprint-3inch-01/)
- [UAVModel toothpick and ultralight 3 inch build guide 2026](https://blog.uavmodel.com/?p=4380)
- [UAVModel 3.5 inch sub-250 g build guide 2026](https://blog.uavmodel.com/?p=4004)
- [CASA drone safety rules](https://www.casa.gov.au/drones/drone-rules/drone-safety-rules)
- [CASA flying first person view](https://www.casa.gov.au/drones/drone-rules/flying-first-person-view)
- [CASA FPV flyer](https://www.casa.gov.au/sites/default/files/2022-12/know-your-drone-flying-first-person-view-flyer.pdf)
- [DroneXL on CASA’s AVLOS proposal](https://dronexl.co/2026/12/17/casa-avlos-fpv-visual-observer-proposal-australia/)
- [ACMA LIPD class licence](https://www.acma.gov.au/licences/low-interference-potential-devices-lipd-class-licence)
- [Powertec summary of 5725–5850 MHz limits](https://portal.powertec.com.au/industry-resources/countries-territories/asia-pacific/australia/spectrum/au-5725-5850-mhz)
- [Phaser FPV](https://phaserfpv.com.au/), [BuzzFPV](https://buzzfpv.com.au/), [FPV Faster](https://www.fpvfaster.com.au/)
