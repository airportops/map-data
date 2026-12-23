# Airport maps

The airport maps in our game, made from [OpenStreetMap](https://www.openstreetmap.org/copyright).

© OpenStreetMap contributors. Available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/); the full text is in [LICENSE](LICENSE).

## San Diego (`ksan/`)

| File | What it holds |
|---|---|
| `ksan.json` | Runway, taxiways, stands, aprons, terminals, buildings, coastline |
| `ksan_ramp.json` | Gates, the new Terminal 1's stands, service roads, jet bridges |
| `ksan_shore.json` | The shoreline round the airport in finer detail, as triangles |
| `ksan_docks.txt` | Where the ramp vehicles stop at each stand, and their ways in and out, in the game's own compact format |
| `terminal.json` | Check-in, checkpoints, exits, customs and baggage belts in the terminals. `conf` is how sure a count is: C from an official source, S from a secondary one, I our estimate. `errorM` is how far off a position may be, in metres |

Positions are in nautical miles east (`x`) and north (`y`) of runway 27's landing threshold, whose latitude and longitude are `origin` in `ksan.json`. Runway thresholds are from OurAirports and AirNav.

Not for navigation.
