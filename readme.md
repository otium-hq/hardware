# parts 🪑

![](https://img.shields.io/gitlab/pipeline-status/otium-hq/parts?branch=main&logo=gitlab)

> Everything OTIUM makes or finishes itself: tiles, cases and stands. One repo, because the server and the TV streamer share a tile, and all of them share the same tools. See the [system](../otium/readme.md).

## Products

| Folder | What | Sets |
|---|---|---|
| [`tile/`](tile/readme.md) | solid walnut face floating on Framework's slotted tile, for the server's front (21) and the streamer's (3) | walnut. Black and white use Framework's own black and gray tiles |
| [`server_case/`](server_case/readme.md) | Framework's own case, painted satin silver | white, walnut |
| `tv_case/` | our case for the TV streamer, three tiles across the front | all |
| `speaker_base/` | makes the Edifier (D32 and D12) and the puck one unit: one solid piece, no feet, set back underneath so it looks like it floats | all |
| `phone_case/` | Fairphone's own black case, with our panel filling the window in its back. The case's edge holds the panel: no screws, no glue. A small OTIUM mark near the bottom. Comes with every phone | all |
| `phone_stand/` | charging dock the phone stands on in its case, comes with every phone | all |

A folder appears when its work starts. Everything about a product is in its folder, so any of them can go without breaking the rest. One link is wanted: `tv_case/` takes its size from `tile/`.

```
<product>/
├── readme.md   what it is, how it's built, commands
├── cfg.yml     sizes, materials, the owner's sign-off
├── cad/        shape, drawings, pictures
├── sim/        calculations, shop rules, tests
├── vendor/     other makers' files, with credit
└── order/      order.md and what the shops get
```

> a product without code, like `server_case/`, only has what it needs

```
              tile ──────────┬──────────────┐
                             ▼              ▼
 Framework's case ─► server front    streamer board ─► tv_case
```

> the streamer's board comes first: its size, ports and heat decide the case <br>
> no metal near the streamer's Wi-Fi antenna, tiles and paint included: metal there weakens the signal. Measure the Wi-Fi with the case on and off <br>
> the case's front is a whole number of tiles, so a new tile is tested in both

```
 phone + its case ──► phone_case ──► phone_stand
 USB-C cable + plug ─────────────────────┘
```

> no metal in the panel or its finish: the phone's antennas are near. Test mobile signal, Wi-Fi, GPS and tap to pay with and without the panel <br>
> the panel lies on a thin sheet, a bit wider than the window, level with the case. By the listed sizes there's about 1.9 mm for both: try it on a real phone and case first <br>
> Fairphone's card holder and finger loop come out of the same window, so it's the panel or one of them <br>
> the stand looks like the server's and the streamer's tiles, in walnut, gray and black. The walnut one has a thin brass line around its base: test the phone's signal on the stand too <br>
> it charges by cable: the Fairphone (Gen. 6+) has [no wireless charging](https://support.fairphone.com/hc/en-us/articles/24463093338898-The-Fairphone-Gen-6-FAQ). A standard USB-C cable (60 W, for a 30 W charger) goes straight through, no electronics of our own <br>
> the phone's weight rests on the stand, never on the plug, and the plug still fits with the case on <br>
> the stand is low, so the cable needs an angled plug on the phone's side: we include one. A weight inside keeps the stand from tipping when somebody taps the top of the screen: test that with a printed one first <br>
> upright at a reading angle, because that's where the morning brief is read. The phone's microphone and speaker stay free <br>
> costs for the shop, for the case and the stand each: materials, finishing, our setup time

```
 Edifier's feet + the puck's openings ──► speaker_base
```

> people carry it like a tray: the sides are set back underneath, deep enough for fingers. Speaker, base and puck come along in one go <br>
> the speaker's own feet stand in shallow dents, so there's no drilling and no glue <br>
> the puck sits almost level with the top, and its white underside shows below the front edge. Its speaker holes are in that strip and stay open <br>
> the puck's mute switch is on its side: leave room for a finger <br>
> solid aluminum is too heavy for the D12's base, so that one is hollow underneath <br>

## From file to part

```
 tag tile-v1 ─► checks ─► release: files + order.md
                                   │
                        owner uploads, checks the price, pays
                                   │
                        samples arrive ─► what we found goes into order.md
                                   │
              good ─► owner signs off ─► tag the full set
              bad ──► fix ─► next tag
```

> `order.md`: the shop, which file goes there, material, quantity, highest price, and what the sample has to answer <br>
> a sample's tag works without the sign-off, a full set's doesn't

## Commands

```bash
uv sync
uv run poe checks   # format and lint, all products
uv run poe sim      # tests, all products
```

A product's own commands start with its name, like `poe tile-build`, and are in its readme.
