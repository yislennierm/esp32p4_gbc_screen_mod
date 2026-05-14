# Implementation Model

The GBC project should be implementable from a flowgraph and block model, not from scattered handwritten glue.

## Core Model

The product graph should distinguish these layers clearly:

- `Intent`: what the project is trying to do
- `I/O And Targets`: external source and destination hardware
- `SDK And Runtime`: tasks, drivers, queues, buffers, services
- `ESP32-P4 Blocks`: concrete on-chip resources and ownership
- `Telemetry`: optional observation surfaces

## Product Rule

The flowgraph is the main implementation workspace.

That means the graph should eventually drive:

- project validation
- ownership checks
- parameter generation
- telemetry selection
- firmware build selection

## Telemetry Rule

Telemetry is per block, not global.

Examples:

- GPIO telemetry is not the same shape as I2C telemetry
- FreeRTOS telemetry is not the same shape as SPI telemetry
- LCD capture telemetry is not the same shape as USB transport telemetry

Each block should declare:

- capabilities
- parameters
- telemetry channels
- safe defaults
- ownership expectations

## Migration Rule

The graph can become the source of truth incrementally, but it must not erase or destabilize the current working GBC path while that transition happens.
