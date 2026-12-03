<p align="center">
  <img src="assets/banner.svg" alt="SakuraIO — Adaptive I/O scheduling for Linux 5.4, 6.6 and 6.12" width="100%">
</p>

<p align="center">
  <strong>Read responsiveness. Bounded write pressure. One shared implementation.</strong><br>
  Linux 5.4, 6.6 &amp; 6.12 · 64-bit · blk-mq · GPL-2.0-only
</p>

SakuraIO is a flash-oriented Linux I/O scheduler by [Madara273](https://github.com/Madara273). It combines deadline aging, sector locality and adaptive background-write admission. Its name in the kernel and sysfs is **`sakura`**.

## Design

Requests are separated into realtime, read, synchronous-write, background-write, maintenance and idle lanes. Expired requests take precedence, while a bounded read burst balances reads against pending writes. Sector-position tracking keeps dispatches local within a lane.

During mixed read/write workloads, completion latency can reduce background-write concurrency. Admission recovers as read latency improves. The controller does not throttle pure read or pure write workloads through this adaptive limit.

## Compatibility

| Target | Status | Integration |
| :--- | :--- | :--- |
| Linux 5.4, Sakura Android tree | Shared sources compile-checked with `-Werror` | [5.4 patch](patches/linux-5.4-integration.patch) |
| Linux 6.6.118, [OMOBEP OnePlus 13](https://github.com/Madara273/omobep_oneplus-13-kernel-common) | ARM64 kernel built with Android Clang 21 and ThinLTO | [6.6 patch](patches/linux-6.6-integration.patch) |
| Linux 6.12, Nezuko Canoe tree | Shared sources and elevator integration compile-checked with ThinLTO/KCFI | [6.12 patch](patches/linux-6.12-integration.patch) |

The source uses `LINUX_VERSION_CODE` checks for the block-layer API differences. Other kernel versions and vendor backports need their own validation. These patches target trees without an existing Sakura integration; a vendor tree may require context adjustments.

SakuraIO is built **into the kernel**, using its internal block-layer interfaces. The provided Kconfig option is a boolean, not a loadable-module option. Zoned devices are unsupported; the integration patches preserve the existing default scheduler for them. Existing queue-eligibility checks also remain in place.

Runtime validation of this version is still pending. Results depend on the device and workload; identical behavior or a performance improvement is not guaranteed.

## Integrate

From the root of your kernel checkout, set the path to this repository:

```sh
SAKURAIO=/absolute/path/to/Sakura-IO-Scheduler
cp -a "$SAKURAIO/block/sakura" block/
```

Apply **one** patch matching your kernel:

```sh
# Linux 5.4
git apply --check "$SAKURAIO/patches/linux-5.4-integration.patch"
git apply "$SAKURAIO/patches/linux-5.4-integration.patch"
```

```sh
# Linux 6.6.118 (OMOBEP)
git apply --check "$SAKURAIO/patches/linux-6.6-integration.patch"
git apply "$SAKURAIO/patches/linux-6.6-integration.patch"
```

```sh
# Linux 6.12
git apply --check "$SAKURAIO/patches/linux-6.12-integration.patch"
git apply "$SAKURAIO/patches/linux-6.12-integration.patch"
```

On OMOBEP, the 6.6 patch uses `elevator_find_get(q, "sakura")` to check queue features. The 6.12 API takes only the scheduler name. Apply the patch to a clean tree before enabling Sakura in `arch/arm64/configs/gki_defconfig`.

Enable these options in your device defconfig, or merge the supplied [configuration fragment](config/sakura.config) through your normal kernel build process:

```text
CONFIG_MQ_IOSCHED_SAKURA=y
CONFIG_MQ_IOSCHED_SAKURA_DEFAULT=y
```

The second option makes Sakura the preferred default on eligible non-zoned queues. Leave it disabled if you prefer runtime selection. Build the kernel with your usual toolchain and device configuration.

**Already integrated?** If your tree already contains `block/sakura` and its Kconfig/Kbuild connections, update the source files in that directory rather than applying the integration patch again. Do not keep duplicate definitions of `MQ_IOSCHED_SAKURA` in Kconfig.

## Select at runtime

Run as root, replacing `sda` with the intended block device:

```sh
cat /sys/block/sda/queue/scheduler
echo sakura > /sys/block/sda/queue/scheduler
cat /sys/block/sda/queue/iosched/stats
```

Brackets mark the active scheduler, for example `mq-deadline kyber [sakura] bfq`. Available alternatives depend on the kernel configuration. To switch back, select a scheduler shown in that device's list:

```sh
echo mq-deadline > /sys/block/sda/queue/scheduler
```

## Controls

Controls appear under `/sys/block/<device>/queue/iosched/` while Sakura is selected. Latency targets and expiry values guide scheduling; they are not end-to-end latency guarantees.

| Attribute | Default | Range | Purpose |
| :--- | ---: | :--- | :--- |
| `adaptive` | `1` | `0–1` | Enable adaptive background-write admission |
| `read_target_us` | `2000` | `1–1000000` µs | Read-latency feedback target |
| `read_burst_kb` | `256` | `4–4096` KiB | Read-burst budget when writes are pending |
| `rt_expire_ms` | `4` | `1–60000` ms | Realtime-lane expiry |
| `read_expire_ms` | `8` | `1–60000` ms | Read-lane expiry |
| `sync_write_expire_ms` | `16` | `1–60000` ms | Synchronous-write expiry |
| `write_expire_ms` | `100` | `1–60000` ms | Background-write expiry |
| `maintenance_expire_ms` | `500` | `1–60000` ms | Maintenance-lane expiry |
| `idle_expire_ms` | `200` | `1–60000` ms | Idle-lane expiry |
| `stats` | Read-only | — | Queue, dispatch, admission and feedback counters |

Changing `adaptive` or `read_target_us` resets the feedback generation and restores the full background share. Statistics include outstanding requests, background requests in flight, per-lane dispatch counts, merges, expired requests, admission limits and controller adjustments.

## Source layout

```text
block/sakura/
  Kconfig       Kernel configuration options
  Makefile      Native Kbuild integration
  scheduler.c   Classification, merging and dispatch
  control.c     Request lifecycle and adaptive admission
  sysfs.c       Runtime controls and statistics
  sakura.h      Shared state and version compatibility
  policy.h      Controller policy helpers
config/         Defconfig fragment
patches/        Integration patches for each kernel family
assets/         README banner
```

## Origin and license

Created by **Madara273** in [Sakura.MTX-OP9-Pro](https://github.com/Madara273/Sakura.MTX-OP9-Pro/commit/ff6b393338e706fbe5256fe861231365f3d75435), then adapted for Linux 5.4 and 6.12 in [Nezuko](https://github.com/Madara273/Nezuko-Kernel-SM8850-45273/commit/259aedf8f974e15725d9c5b36ece82472ddd471c).

Licensed under [GNU GPL version 2 only](LICENSE). Source files carry the `GPL-2.0-only` SPDX identifier.
