# Piloted Drone Swarm (PiDS) Simulator

Plan a flight of up to 60 drones, each with its own pilot. Change the inputs to see roughly how long the flight takes, how much battery it uses, and whether the drones have enough space. The results are estimates for classroom use.

**Live page:** https://gigaray.github.io/pids/

Inspired by the UCI [ECPS 295](https://www.techrxiv.org/doi/full/10.36227/techrxiv.175695608.82891552/v1) Drone class (Fall 2026), the PiDS Simulator is an independent project by Abhijit Rao.

> This simulation is not a flight authorization tool, and it may not conform to the FAA regulations for your locality. The example location, UCI-ARC, is in Class C controlled airspace (SNA) with a ceiling of 50 ft (15 m) AGL.

## What it shows

- Launch order by set and row, with the status of every drone at any moment
- A timeline of climb, loiter and descent for each launch
- Longest flight and battery used
- Pad spacing and fence size, checked against GPS drift
- Saved cases side by side, and a CSV file for Excel

## How the main numbers are worked out

| Value | Rule |
|---|---|
| `num_rows` | drones in the largest set ÷ `drones_per_launch`, rounded up |
| `launch_interval_s` | climb time + `climb_buffer_s` |
| `descent_interval_s` | descent time + `descent_set_wait_s` + `human_response_s` |
| `pad_spacing_across_m` | 139 m (455 ft) ÷ (`num_sets` × `drones_per_launch`) |
| `pad_spacing_deep_m` | 99 m (324 ft) ÷ `num_rows` |
| Minimum pad spacing | d ≥ 4δ, where δ is `gps_drift_m` |
| Gap between fences | 2δ |
| Battery use | hover, climb and descent current from momentum theory, with an assumed overall efficiency |

The page has a definition for every input and result.

## Live conditions

The panel at the top shows conditions now at UCI-ARC. Daylight is worked out in the page. Wind, temperature, Kp and the flight rating come from the [UAV Meteo](https://uavmeteo.com/) API, which needs no key. Weather data: [Open-Meteo.com](https://open-meteo.com/) (CC BY 4.0) and NOAA SWPC. It is a planning aid, not flight clearance, and it does not change the simulation.

**Left out:** wind, differences between pilots, radio load and time powered on the pad. All times use the higher loiter height and are rounded to whole seconds.

## Run it

Open `index.html` in a browser. There is nothing to install or build. The Lexend font loads from Google Fonts; without a connection, the page uses a font on your computer.

## Credits

Specification by Abhijit Rao: swarm scheduling, kinematic limits, minimum pad separation and low-glare interface design.
Implementation: generative AI (Claude Opus 5.6), with human review at each step.

## License

© 2026 Abhijit Rao. Shared for academic and research purposes under the [PolyForm Noncommercial License 1.0.0](LICENSE.md). Comments, collaboration and attribution are welcome. Please open an issue for suggestions and corrections.
