# ESP32-P4 GBC Screen Mod

Dedicated Game Boy Color screen-mod project built on the broader ESP32-P4 lab workflow.

This repository is the project-facing counterpart to the reusable lab platform:

- Lab platform: `https://github.com/yislennierm/esp32_mod_lab`
- Product project: `https://github.com/yislennierm/esp32p4_gbc_screen_mod`

## Purpose

This repo exists so the GBC screen-mod can evolve as its own product without forcing every product decision back into the generic ESP32-P4 lab.

The separation is:

- `esp32_mod_lab`: reusable lab UI, probing, browser flashing, telemetry tooling, shared blocks
- `esp32p4_gbc_screen_mod`: the concrete GBC project, product defaults, project docs, and eventually project-owned firmware/runtime code

## Firmware Build Profiles

Every project build should exist in three forms:

- `lab`: probing, reverse engineering, validation, and destination bring-up
- `telemetry`: the runtime path plus selected observability for chosen blocks
- `production`: clean shipping-oriented firmware with no unnecessary lab code

The design rule is strict:

`production` should be as close as possible to the equivalent hand-written ESP-IDF application, not a lab runtime with features hidden behind flags.

## Current State

The currently proven GBC implementation still lives in the lab repository while the split is migrated carefully. That is intentional:

- the known-good production mirror on hardware must remain recoverable
- the lab UI and graph work can continue without destabilizing the product path
- GBC-specific structure and metadata can move here first, followed by stable firmware slices

## Repository Layout

- `docs/`: project architecture, build-profile rules, recovery notes
- `project/`: the current project manifest and flowgraph-facing metadata
- `profiles/`: source and destination profile ownership for this product
- `firmware/`: future home for GBC-owned `lab`, `telemetry`, and `production` implementations
- `flowgraphs/`: future graph definitions and reusable graph fragments

## Near-Term Plan

1. Keep the current known-good mirror recoverable from the lab repo.
2. Mirror the three-build project model here.
3. Move GBC-specific product metadata and stable target code into this repo deliberately.
4. Keep the lab able to build, flash, and monitor this project through all three build profiles.
