# Repo Split

This repository exists so the Game Boy Color screen-mod project can evolve independently from the generic ESP32-P4 lab.

Rules for the split:

- Do not break the known-good working production firmware while reorganizing.
- Keep build flavors aligned across repos: `lab`, `telemetry`, `production`.
- Prefer moving stable, project-specific code only after the replacement path is understood.
- Keep recovery and flash procedures explicit in both repos.
- Treat the lab repo as the reusable platform and this repo as a concrete product/project implementation.
