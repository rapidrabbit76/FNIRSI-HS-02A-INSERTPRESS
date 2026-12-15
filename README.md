![FNIRSI HS-02A heat-set insert press with a quick-release cam and adjustable depth stop](docs/banner.png)

English · [한국어](README.ko.md) · [CC BY-NC-SA 4.0](#license)

**[Download the X2D print project](https://github.com/rapidrabbit76/FNIRSI-HS-02A-INSERTPRESS/releases/latest/download/HS02A-X2D.3mf)** · [Edit in SolidCraft](cad/HS02A.sc) · [Open the STEP assembly](cad/HS02A.step)

# FNIRSI HS-02A heat-set insert press

This 3D-printable press guides the FNIRSI HS-02A soldering iron straight down as you seat brass threaded inserts in printed parts. The carriage slides on a printed column and uses two rubber bands for the return. You can build it without a metal rail, bearings or bolts.

Lift the cam lever to remove the iron for soldering. The screen and all three buttons face forward while the iron is mounted.

<p align="center">
  <img src="docs/print-sample.jpg" width="100%" alt="Two views of the assembled press with the HS-02A mounted">
</p>

The dark stripe on the prototype came from a spool change. The two-plate project below prints the entire carriage in white.

## Print

Open `HS02A-X2D.3mf` **as a project** in Bambu Studio. Print each plate once. Each uses a single color, so you can change spools between plates without an AMS.

| Plate | Parts | PLA Basic | Estimated time |
| --- | --- | ---: | ---: |
| 1 · White | Base, column and carriage (3) | 346.45 g | 6 h 31 min |
| 2 · Black | Cam, axle, keeper, cap, four pins and four shims (12) | 51.48 g | 1 h 35 min |
| **Total** | **15 parts** | **397.93 g** | **8 h 06 min** |

| Setting | Value |
| --- | --- |
| Printer | Bambu Lab X2D, 0.4 mm main nozzle, textured PEI plate |
| Layers | 0.20 mm, supports off |
| Wall loops and infill | `Deck` 3 at 10%, `Rail` 4 at 12%, `Slide` 5 at 17%, all other parts 4 at 17% |

You’ll need an HS-02A with a C245 heat-set insert adapter and brass tip, plus two [3 × 70 mm rubber bands](https://www.daisomall.co.kr/pd/pdr/SCR_PDR_0001?pdNo=1064872). If the carriage rocks, use thin strips of [12 mm clear tape](https://www.daisomall.co.kr/pd/pdr/SCR_PDR_0001?pdNo=1023427) along its inner guides to take up play.

## Assemble and release

![Assembly render showing the cam lever, return bands, parking pin, depth shims and storage trays](docs/assembly.png)

The render shows the two-plate color scheme. The teal bands and the iron are supplied separately.

1. **Column.** Place `Deck` with the seven tip pockets on the left. Insert `Rail` with the row of holes at the bottom and the two offset holes toward the front. Secure it with the longest pin, `FootKey`.
2. **Carriage.** Slip `Shim1` through `Shim4` onto the column, then fit `Slide` with its V-groove facing forward and the band hooks at the bottom. Fit `Crown` with the cable slot to the rear. Insert `TopKey` and stretch one band between the hooks on each side.
3. **Cam.** Raise the carriage and insert `Park` beneath it. With the lever pointing up and the three finger grooves facing you, place the round end of `Cam` between the front supports. Push `Axle` through from the left. Drop `Keeper` into the slot at its right end. When locked, the grooves face down.
4. **Iron.** With the iron cool and unplugged, lower it tip-first until the silicone grip rests on the ledge. Face the controls forward and press the lever down. To remove the iron, park the carriage, lift the lever and pull the cool iron straight up.

![Cam positions: lift the lever to release the iron and press it down to lock](docs/release.png)

## Set the depth and check the fit

The `Stop` holes are 10 mm apart. Each shim has one hole per millimeter of thickness. Raise the shims you need, then insert `Stop` beneath them. For example, if the tip extends 55 mm below the carriage and the workpiece is 20 mm tall, use the 70 mm stop position with the 2 mm and 3 mm shims above it.

**First build:** All 15 printed parts fit together. Two pins fit loosely, and the carriage has some play on the square column. Check that the pins stay seated before use. CAD checks covered 100 mm of travel and 95° of cam rotation. Repeated pressing and prolonged heating still need testing.

Before heating, remove `Park` and make ten gentle presses on a scrap block. Check that the iron stays put, the lever stays closed and the tip clears the empty deck by at least 2 mm. Stop if hot metal touches PLA or the clamp loosens as the iron heats up.

## License

© 2026 [rapidrabbit76](https://github.com/rapidrabbit76). The original design files, print project, documentation and images are licensed under [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). See the [full license](LICENSE).

You may print, modify and share this design for noncommercial purposes. When sharing, credit **rapidrabbit76**, link to [this project](https://github.com/rapidrabbit76/FNIRSI-HS-02A-INSERTPRESS) and the license, and indicate any changes. Share adaptations under the same license or a compatible license allowed by its terms.

**Commercial use requires separate permission** where copyright or similar rights apply. This includes selling the files or selling prints that reproduce protected design elements.

## Acknowledgments

I designed this press with **gpt-6.3-astra-medium** and [**SolidCraft**](https://solidcraft.io/). The model helped me iterate on the quick-release mechanism and write the CAD scripts. I used SolidCraft to build the parametric assembly and check the motion of the carriage and cam.
