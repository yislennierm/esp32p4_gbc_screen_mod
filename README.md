# ESP32-P4 GBC Screen Mod

Dedicated Game Boy Color screen-mod project built on the broader ESP32-P4 lab workflow.

This repository is the project-facing counterpart to the lab platform repository:

- Lab platform: `https://github.com/yislennierm/esp32_mod_lab`
- Project repo: `https://github.com/yislennierm/esp32p4_gbc_screen_mod`

## Build Profiles

The project is being organized around three firmware build types:

- `lab`: research, probing, reverse engineering, and controlled experiments
- `telemetry`: selected observability and runtime monitoring for chosen ESP32-P4 blocks
- `production`: clean shipping-oriented firmware with no unnecessary lab tooling

## Current Direction

The immediate goal is to keep what already works on hardware while separating concerns:

- the reusable ESP32-P4 lab stays in `esp32_mod_lab`
- the GBC screen-mod product path lives here with more accurate naming
- firmware build, flash, and recovery workflows should stay aligned between the two repos

## Near-Term Plan

1. Mirror the proven three-build structure from the lab repo.
2. Move GBC-specific product code and documentation into this repo deliberately.
3. Keep the production recovery path explicit so known-good firmware can always be restored.
4. Let the lab tool eventually build and flash `lab`, `telemetry`, and `production` variants for this project.

## Status

Initial repository scaffold only. Working firmware remains in the lab repository until the split is migrated carefully.
