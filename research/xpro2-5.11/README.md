# X-Pro2 5.11 — what this checkout knows

This directory carries the X-Pro2 work of this branch: what was established, how to
reproduce it, and what still needs a physical camera. It is written for whoever
picks the work up next, on a machine that can drive a real X-Pro2.

## Status of the nine camera-free tasks

| # | Task | Status |
|---|---|---|
| 1 | Physical controls 31 of 36 | Established: the plan declares 36 inputs, 31 are supported and 5 are mechanical. The emulator delivers them to the firmware once idle stop is off (see `FINDINGS.md`). |
| 2 | `RunScene::Xpp` and `inputs.sensor_image` | Implemented on this branch. |
| 3 | Eye sensor `i2c0` | Declared from firmware evidence; the emulator shows the firmware polling `0x39` on bus 1 and never touching `0x44` on bus 0. Measured values still need a camera. |
| 4 | `Session::set_picture` for XPP | Implemented on this branch. |
| 5 | Live-view source notice | Implemented on this branch. |
| 6 | `camera-mount/build.rs` finds clang and ld.lld | Implemented on this branch. |
| 7 | libjpeg linked statically | Implemented on this branch. |
| 8 | Workspace tests and clippy on Windows | `cargo clippy --workspace --all-targets --all-features -- -D warnings` passes, excluding the Tauri application. |
| 9 | `settings/first-start.generated.json` | Blocked. There is no generator in the repository, and the boot path this branch runs never reads the flash device (measured: two words). See `FINDINGS.md`. |

## Read next

1. `FINDINGS.md` — the three things worth knowing before touching the emulator:
   idle stop and physical input, reading the I2C bus, and the Cortex-R5 controls.
2. `UPSTREAM.md` — how this branch differs from current upstream, and the
   order in which work should be carried over.
3. `reports/status-2026-11-21.md` — the full record: every measurement, every log,
   every correction, in the order it was found.
4. `reports/handover-2026-11-25.md` — how to set up a Windows machine, and the
   read-only data to collect from a physical body.
5. `CAMERA-SESSION.md` — the checklist for the session that has the camera: set up,
   reproduce, collect, and where each result belongs.

## Scripts

The scripts need the firmware update and the SD boot image, which are not in this
repository. Point them at local copies:

```sh
export FUJIMOD_XPRO2_DAT=/path/to/FWUP0008.DAT
export FUJIMOD_FFBOOT=/path/to/ffboot.bin

python research/xpro2-5.11/scripts/boot.py       # boot to quiescent and print the regression markers
python research/xpro2-5.11/scripts/menu.py       # press keys and print the screen digest
python research/xpro2-5.11/scripts/i2c.py        # print every I2C transfer the boot makes
```

They install the extension from `bindings/python` first: `python scripts/python_extension.py`.

## What needs a camera

- **Measured on a real X-Pro2 5.11 (`2026-11-30`, FF80 service session)**:
  - Identity confirmed: `Product: "X-Pro2"`, `InternalVersion: "2.45"` (FW 5.11), `Framework: "1.00"`, debug console `setname` = `LX11`.
  - Eye-sensor settings keys read from both `ConfigurationView::Ram` and `ConfigurationView::Storage` (`capacity 0x420000`, `page 256`): `0x11a2 = 0x08` (matches default `0x08`), **`0x11a4 = 0x4a`** (differs from firmware default `0x40`; adjacent `0x11a3 = 0x40`), `0x11a9 = 0x04` (matches `0x04`), `0x11ac = 0x03` (matches `0x03`); also `0x11b1..0x11b3 = 0x1e, 0x0a, 0x0a`.
  - Full `0x420000`-byte `ConfigurationView::Ram` captured locally outside git; first `0x40000` bytes are byte-identical to the local runtime `settings.bin`.
  - `ReadMemory` unlocked temporarily in RAM only (`guard_offset = 0xa3 = 1`, `debug_offset = 0xf7 = 1`, then restored `0xf7 = 0` before closing):
    - `0xe87592 = 0x0100`, `0xe87594 = 0x6400`, `0xe875d4 = 0x0000` (unchanged between eyepiece uncovered and covered).
    - `i2c0` (`0xfff1f000`) remained at DesignWare reset defaults (`IC_CON=0x7f`, `IC_TAR=0x1055`), confirming `0x44` on bus 0 is unused.
    - `i2c1` (`0xfff20000`) actively alternated `IC_TAR` between `0x39` (eye sensor) and `0x36` (fuel gauge) with `IC_CON=0x65`.
    - Live key scanner (`0x00e29a98`) presses confirmed front Fn2 (`bright_frame_simulation_button`) = `row 93` (`phys=29`), rear Metering/Fn3 (`metering_button`) = `row 7` (`phys=37`), and both directions of `viewfinder_selector`: away from lens (EVF/OVF) = `row 95` (`phys=44`, GPIO bank 7 bit 4), toward lens (ERF/OVF zoom, currently unmapped in `control-ids.generated.json`) = `row 96` (`phys=45`, GPIO bank 7 bit 3).
    - Live hardware snapshot captured: GPIO 16 banks (`0xfff0c000` `+0x14`), ADC 12 channels (`0xfff19000`), and PLL lock status (`0xfff0b06c = 0x1f`).
- **Still needed**:
  - Direct I2C register replies of `0x39` (bus 1) if exact non-zero proximity counts are needed for REC/EVF switching.
  - A repository generator/locator for `settings.generated.json` and `first-start.generated.json` (task 9) using the captured configuration store layout.
