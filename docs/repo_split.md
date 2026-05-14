# Repo Split

This repository exists so the Game Boy Color screen-mod project can evolve independently from the generic ESP32-P4 lab.

## Split Principle

The lab is the reusable platform.

This repo is the product implementation.

That means:

- shared probing, browser flash, graph tooling, and reusable block infrastructure can stay in the lab repo
- project-specific defaults, product structure, telemetry decisions, and eventually product firmware should live here

## Rules

- Do not break the known-good working production firmware while reorganizing.
- Keep build flavors aligned across repos: `lab`, `telemetry`, `production`.
- Prefer moving stable, project-specific code only after the replacement path is understood.
- Keep recovery and flash procedures explicit in both repos.
- Treat the graph as the long-term implementation workspace, not just as a visualization.
