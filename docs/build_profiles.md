# Build Profiles

The GBC project uses three explicit build profiles.

## `lab`

Purpose:

- probe pins and buses
- validate assumptions
- inspect live capture behavior
- drive controlled destination tests
- collect evidence and timings

Properties:

- browser/workbench control path available
- safe defaults preferred over raw throughput
- can expose invasive controls such as pin forcing and diagnostics

## `telemetry`

Purpose:

- keep a near-product runtime path
- expose only selected monitoring surfaces for chosen blocks
- support troubleshooting without carrying full lab behavior

Properties:

- telemetry must be opt-in per block
- monitored channels must be explicit
- data volume and timing overhead must stay bounded

Examples:

- GPIO: level, edge count, ownership
- I2C: transaction rate, bus busy, nack count
- I2S: actual sample rate, DMA fill, underrun or overrun
- SPI: transfer rate, queue depth, errors
- FreeRTOS: task state, runtime share, stack watermark

## `production`

Purpose:

- ship the actual product runtime
- minimize extra code and avoid debug-path coupling

Properties:

- no unnecessary browser control path in the hot loop
- assembled from the same project model, but generated as a clean runtime
- should stay close to the structure a strong engineer would write directly in ESP-IDF

## Design Rule

`lab` and `telemetry` exist to accelerate development and diagnosis.

`production` exists to be the product.
