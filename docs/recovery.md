# Recovery

The GBC project must always preserve a known-good way back to the working production mirror.

## Current Known-Good Production State

Associated lab-repo commit:

```text
3dca664ff579674dc15f58b669ef68f9ee29112e
```

Observed runtime on device:

- mode: `production_mirror_overlap`
- about `29.863 FPS`
- no dropped frames
- no capture failures
- no draw failures

## Known-Good Restore Command

Run from the lab repository:

```sh
DEST_SPI_LCD_RAW_SPI=1 DEST_SPI_LCD_PCLK_HZ=70000000 PRODUCTION_MIRROR_MODE=2 ./scripts/flash_production_mirror.sh ${ESP32P4_PORT}
```

Important:

- do not use the bare production flash script if the goal is to restore the currently known-good mirror
- the verified good image depends on `DEST_SPI_LCD_RAW_SPI=1`
- the verified good image depends on `DEST_SPI_LCD_PCLK_HZ=70000000`
- the verified good image depends on `PRODUCTION_MIRROR_MODE=2`

## Migration Rule

Do not move or rewrite proven firmware here until the return path to the working production image is explicit and tested.
