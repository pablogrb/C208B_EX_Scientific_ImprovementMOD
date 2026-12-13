# C208B EX Scientific Improvement MOD

An MSFS 2024 Community mod for the Cessna 208B Grand Caravan EX scientific observations variant. It enables up to two mission specialists to be loaded into the existing cabin seats using the EFB.

## Requirements

- Microsoft Flight Simulator 2024 and the C208B EX scientific observations aircraft.
- The mod is intended to work alongside the [C208B EX Caravan Improvement Mod](https://flightsim.to/addon/104577/msfs-2024-c208b-ex-caravan-improvement-mod); that mod is optional and is not modified by this package.

## Installation

1. Download and extract the release archive, or download and extract the GitHub repository.
2. Copy the `C208B_EX_Scientific_ImprovementMOD` package folder into your MSFS 2024 `Community` folder. The folder directly inside `Community` must contain `manifest.json`, `layout.json` and `SimObjects`.
3. Restart the simulator if it was running.

Your `Community` folder location depends on where your simulator packages are installed. For a standard Steam installation it is commonly under `%APPDATA%\Microsoft Flight Simulator 2024\Packages\Community`.

To uninstall, close the simulator and remove the `C208B_EX_Scientific_ImprovementMOD` folder from `Community`.

## Use

Select the scientific observations variant and use the EFB loading controls to add or remove up to two passengers. They appear in the existing specialist seats and contribute to aircraft payload weight.

The scientific electrical system adds separate LiDAR and camera circuits, each including a stabilized mount, on a protected scientific-equipment bus. The cockpit 115 VAC switch controls both circuits together; the switch's tooltip still says INOP. Inspect the circuits through the simulator electrical debug window. EFB equipment controls and crew restrictions are not implemented yet.

## Technical documentation

See [Mission specialist implementation](docs/mission-specialists.md) for configuration details and verification notes.

See [Scientific electrical system](docs/scientific-electrical.md) for loads, protection, limitations and the incremental simulator test procedure.