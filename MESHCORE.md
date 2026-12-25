# MeshCore nRF52840 OTA experiments

The `meshcore-ota` branch starts at Zephyr v4.3.0,
`3568e1b6d5cdd51a6b964a2a1d6d29200fea2056`. The
[MeshCore overlay and build scripts](https://github.com/mikecarper/MeshCore/tree/keymindCascade/examples/zephyr_rak3401)
live in MeshCore. Build from `meshcore-ota` for the pinned Zephyr sources.
The fork's `main` branch tracks a different upstream revision. The overlay
does not change upstream kernel or radio code.

## Repeater recovery and OTA storage

- [Tested capacities and paired loader installation](https://github.com/mikecarper/MeshCore/blob/keymindCascade/examples/zephyr_rak3401/S140_LOAN.md)
- [BLE recovery on RAK3401, T096, GAT562 30S and MeshTower V2 SD](https://github.com/mikecarper/MeshCore/blob/keymindCascade/examples/zephyr_rak3401/REPEATER_DFU.md)
- [Local S140 compression on RAK3401 and T096](https://github.com/mikecarper/MeshCore/blob/keymindCascade/examples/zephyr_rak3401/S140_PACK.md)
- [OTAFIX field loader](https://github.com/mikecarper/Adafruit_nRF52_Bootloader_OTAFIX/blob/feature/ota-delta-apply/docs/gp37-field.md)

The recovery build needs a matched loader and applications. A 696 KiB
app with four spare settings pages can stage a 296 KiB signed delta with
Zephyr BLE recovery. A full 348 KiB loan suspends BLE recovery until
S140 returns. These figures require the retained RAM profile.

## Reproduce the RAK3401 BLE measurements

Use a west workspace with this repository at `zephyr/` and the following
modules at the revisions in `west.yml`.

| Workspace path | Revision |
| --- | --- |
| `modules/hal/cmsis_6` | `30a859f44ef8ab4dc8f84b03ed586fd16ccf9d74` |
| `modules/hal/nordic` | `7858281d843468fe53c829995fb63f45a227387a` |

Use a full checkout or expand the sparse checkout before building. For
a local checkout prepared with the cached build rules, run
`git sparse-checkout set --no-cone --stdin < .git/info/meshcore-sparse`
from the Zephyr repository root.

Use a Zephyr Python environment with pyelftools and Unicorn 2.1.4, CMake,
Ninja, dtc and Arm GNU 14.2.Rel1. Set `GNUARMEMB_TOOLCHAIN_PATH` to the
toolchain root and `MESHCORE` to the MeshCore checkout on
`keymindCascade`. Start in the Zephyr repository root.

```sh
export ZEPHYR_BASE="$PWD"
export ZEPHYR_TOOLCHAIN_VARIANT=gnuarmemb
cd "$MESHCORE/examples/zephyr_rak3401"
out=$(mktemp -d)
python3 measure.py "$out" --build
python3 verify_callbacks.py "$out"
```

These commands build and check link-only BLE probes. They do not produce
a deployable OTA image. See the overlay's hardware and resident guides
for the RAK3401 and Heltec T096 lab procedures.
