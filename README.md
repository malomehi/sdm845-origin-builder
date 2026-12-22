# Xiaomi SDM845 Kernel Builder with BakaSU

[![Build](https://img.shields.io/badge/build-GitHub%20Actions-blue?logo=github-actions&logoColor=white)](https://github.com/1992Ade/sdm845-origin-builder/actions/workflows/build.yml)
[![Latest release](https://img.shields.io/github/v/release/1992Ade/sdm845-origin-builder?label=latest&logo=github)](https://github.com/1992Ade/sdm845-origin-builder/releases/latest)

> [!IMPORTANT]
> **4.9 is also the newest kernel LineageOS ships for SDM845.** This workflow currently targets only the Xiaomi Mi 8 (`dipper`), not other SDM845 phones such as the POCO F1 or Mi MIX 2S. Mainline Linux runs on some of those other phones only for Linux distributions or bare AOSP test builds, not for LineageOS-based ROMs.
>
> BakaSU builds are published as GitHub Releases and attached to the workflow run.

> **Your warranty is now void.** Flashing a custom kernel can brick your device. You are responsible for what you flash. Always keep a backup of your stock `boot` partition.

## 📱 About This Repository

This repository automates the compilation of a custom **Linux 4.9** kernel for the **Xiaomi Mi 8 (`dipper`) only**. It uses the LineageOS-derived **[Coconutat SDM845 kernel tree](https://github.com/Coconutat/android_kernel_xiaomi_sdm845_lineageos_Exp)**, which includes configs for other SDM845 devices; this workflow does not build or claim support for them.

The workflow builds the kernel with **BakaSU**, using the selected Coconutat branch's **SuSFS version by default** (currently v2.4.0), plus **Baseband Guard**, **NoMount**, **Droidspaces**, **TCP BBR** and the [optimizations](#-optimizations) below. It produces a recovery-flashable `.zip` for `dipper` only, published in a GitHub Release and attached to the Actions run.

> [!WARNING]
> **LineageOS-based ROMs only.** This is a LineageOS kernel. Kernels for LineageOS (and ROMs built on it, such as /e/OS) and kernels for other ROM families such as crDroid are **not interchangeable** on SDM845: one does not boot on the other. Check that your ROM uses the LineageOS `sdm845` kernel before flashing.


**Manual builds only:** run the workflow from the Actions tab. A successful build creates or replaces a release for the selected LineageOS version by default.

**Always the latest LineageOS:** each run picks the most recent LineageOS version available in the Coconutat tree (today `lineage-22.2-BakaSU`, LineageOS 22.2 / Android 15). When a newer LineageOS branch with SuSFS appears (e.g. LineageOS 23 / Android 16), the next manual run switches to it on its own.

---

## 🧩 Included Features

The BakaSU build enables the following kernel features and optimizations:

| Feature | Upstream | What it does | Kernel config |
|---|---|---|---|
| **SuSFS** (currently v2.4.0) | [simonpunk](https://gitlab.com/simonpunk/susfs4ksu), 4.9 port by [JackA1ltman](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd) | Hides root/mounts from detection. `tree` preserves Coconutat's integrated port; `port` migrates to the pinned external 4.9 snapshot (see [SuSFS ports](#-susfs-ports)) | `CONFIG_KSU_SUSFS_*` |
| **Baseband Guard** | [vc-teahouse](https://github.com/vc-teahouse/Baseband-guard) | LSM that blocks writes to the modem/baseband partitions | `CONFIG_BBG=y` |
| **NoMount** | [maxsteeel](https://github.com/maxsteeel/nomount) | Builds the NoMount driver into the kernel (VFS path redirection, nothing in `/proc/mounts`). BakaSU manager integration has not been verified | `CONFIG_NOMOUNT=y` |
| **Droidspaces** | [ravindu644](https://github.com/ravindu644/Droidspaces-OSS) | Namespace/cgroup isolation to run isolated Android/Linux spaces | `CONFIG_NAMESPACES`, `CONFIG_*_NS`, cgroups, netfilter… |
| **TCP BBR + fq** | [Google](https://github.com/google/bbr) (mainline since 4.9) | BBR congestion control **set as default** (the stock Coconutat kernel uses CUBIC), with the **`fq` qdisc as default** so BBR can pace its traffic | `CONFIG_DEFAULT_BBR=y`, `CONFIG_NET_SCH_FQ=y`, `CONFIG_DEFAULT_FQ=y` |
| **Optimizations** | this repo | ZRAM in lz4 by default, power-efficient workqueues, TTL/HL targets, `vm.swappiness` and per-cgroup swappiness up to 200, Cortex-A55 tuning (see [Optimizations](#-optimizations)) | `CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y`… |

> **Droidspaces note:** namespaces, overlayfs, networking and the pids, freezer, devices and net cgroups are enabled, and **per-container memory/swap limits work** (`CONFIG_MEMCG` is on in this kernel). The **CPU limit (`--cpus`) is not available**: it needs `CONFIG_CFS_BANDWIDTH`, which this tree only allows when Qualcomm's **WALT** scheduler is off — and WALT drives CPU frequency and task placement on SDM845, so turning it off would cost performance and battery. The build asks for it, Kconfig drops it, and Droidspaces simply greys out `--cpus`. Droidspaces only ships its two "fix" patches for newer trees (the cgroup one targets `kernel/cgroup/cgroup.c`, which exists only since 4.15). On this **4.9** tree the same function and symbols live in `kernel/cgroup.c`; the build skips the cgroup patch if its fix is already in `cgroup_add_file`, otherwise it retries with the path rewritten and applies it with zero fuzz to prevent a misplaced match. If a patch no longer fits, it is skipped with a `::warning` and the build still completes with the configs enabled. If you use Droidspaces with a systemd-based Linux space, mask the `NetworkManager` and `wpa_supplicant` services inside that space (as noted upstream).

> **TCP BBR note:** on 4.9, BBR has no TCP-internal pacing (it only arrived in 4.13): the kernel's own `tcp_bbr.c` states that BBR **must** run on the `fq` qdisc, otherwise it does not work properly. This 4.9 tree had no config option to make `fq` the default qdisc, so the build **backports the small upstream change** that adds it (`CONFIG_NET_SCH_DEFAULT` + a boot-time call to the existing `qdisc_set_default()`, identical to mainline) and selects `fq`. No `service.d` script is needed any more. The build fails if the final `.config` does not have `CONFIG_DEFAULT_TCP_CONG="bbr"` and `CONFIG_DEFAULT_NET_SCH="fq"`.
>
> Check on the phone (root shell):
> ```sh
> cat /proc/sys/net/ipv4/tcp_congestion_control   # bbr
> cat /proc/sys/net/core/default_qdisc            # fq
> tc qdisc show dev wlan0                          # fq on Wi-Fi (if tc is available)
> ```

### ⚡ Optimizations

The Coconutat kernel already has WireGuard, PSI and memory cgroups. This builder adds what is missing (low risk; the build fails if a config is not in the final `.config`):

| Change | Effect | How to use / check |
|---|---|---|
| `CONFIG_WQ_POWER_EFFICIENT_DEFAULT=y` | Background kernel work runs on CPUs that are already awake instead of waking an idle core | `cat /sys/module/workqueue/parameters/power_efficient` → `Y` |
| **ZRAM in lz4 by default** (was `lzo`) + `CONFIG_CRYPTO_ZSTD=y` | The ROM does not choose a ZRAM algorithm, so the kernel default applies; it was hard-coded to the old `lzo`. **lz4** is much faster, above all to bring apps back from ZRAM, for a slightly lower compression ratio that does not matter with 6–8 GB of RAM. zstd (better compression, more CPU) stays available | `cat /sys/block/zram0/comp_algorithm` → `[lz4]` |
| `CONFIG_IP_NF_TARGET_TTL=y`, `CONFIG_IP6_NF_TARGET_HL=y` | iptables `TTL` / `HL` targets, e.g. to hide tethering from the carrier | `iptables -t mangle -A POSTROUTING -j TTL --ttl-set 64` |
| `vm.swappiness` max 100 → 200 | Lets you make the kernel prefer swapping to ZRAM over dropping app caches. The ROM's value (100) is unchanged | `echo 160 > /proc/sys/vm/swappiness` |
| Per-cgroup swappiness max 100 → 200 | The 4.9 kernel refused memory-cgroup swappiness values above 100 (newer kernels allow 200). Now a module or a manual tweak can set e.g. 150 on a group in `/dev/memcg`. The ROM itself sets none: LineageOS' `init.qcom.rc` tries to give a `bg` group swappiness 140, but that group is never created on LineageOS 22 (memcg lives in `/dev/memcg`), so nothing changes by default | `mkdir /dev/memcg/t; echo 150 > /dev/memcg/t/memory.swappiness; cat /dev/memcg/t/memory.swappiness; rmdir /dev/memcg/t` → `150` |
| `-mcpu=cortex-a55` | Code tuned for the cores of the Snapdragon 845 (Cortex-A75 + Cortex-A55, ARMv8.2) | — |

Not included on purpose: LTO (experimental on this 4.9 tree, and it can rename internal symbols that root/hiding code looks up at boot), MGLRU (too large to backport to 4.9) and a newer LZ4 (its new decompression loop was measured slower on in-order Cortex-A53 cores and with Clang).

---

## ✅ Current Build Target & ROMs

The workflow builds one zip for **Xiaomi Mi 8 (`dipper`) only**. It refuses to install on other device codenames.

| Device | Codename | Test status |
|---|---|---|
| Xiaomi Mi 8 | `dipper` | Current build target; previous builds tested by the maintainer |

> ### 🧪 Testing status
> The workflow currently builds **only `dipper`**. Previous builds of this device were tested, but the current BakaSU configuration has not been validated on hardware. Back up your stock `boot` and test before daily use.

The kernel comes from the LineageOS kernel tree, so it works with ROMs built on the LineageOS `sdm845` 4.9 kernel. Each build records its LineageOS version in the zip name (e.g. `LOS22.2`) — **use a build that matches the LineageOS / /e/OS version on your phone**. Currently:

| ROM | Status | Links |
|---|---|---|
| **LineageOS 22.2** (Android 15) | ✅ Built from the LineageOS source | [LineageOS wiki](https://wiki.lineageos.org/devices/dipper/) |
| **/e/OS** (Android 15, community) | ✅ /e/OS is built on LineageOS 22 | [/e/OS docs](https://doc.e.foundation/devices/dipper/) |

On `dipper`, other ROMs may work only if they are built on the LineageOS `sdm845` 4.9 kernel and the same vendor firmware; they are not tested. ROMs built on another kernel tree, such as **crDroid**, are **not** compatible: LineageOS and crDroid kernels do not boot on each other's ROMs on SDM845. Stock MIUI is **not** supported.

> Make sure your device is on the vendor firmware LineageOS asks for (see the *"Update to a newer vendor firmware version"* section of the LineageOS wiki).

---

## 📦 Which zip should I download?

Each build produces one zip for `dipper`. The filename identifies the root solution:

```
sdm845-<codename>-LOS<lineage>-BakaSU-susfs-<date>.zip
```

For example `sdm845-dipper-LOS22.2-BakaSU-susfs-20261115.zip` for the Mi 8. BakaSU zips, configs, build metadata and checksums are available in both the GitHub Release and workflow run's **Artifacts** section; the matching `arm64-v8a` BakaSU manager APK is attached to the GitHub Release and included in its `SHA256SUMS`. Only the **SuSFS** variant is built: the Coconutat tree has its KernelSU hooks written for SuSFS.

After downloading the files listed in `SHA256SUMS` into the same directory, verify them with:

```sh
sha256sum -c SHA256SUMS
```

### Getting a BakaSU build

Run **Build Xiaomi SDM845 Kernels with BakaSU** from the Actions tab. Download the `sdm845-dipper-bakasu` artifact for the kernel zip, build config, `build-info-dipper.json` and checksums, or get those plus the matching `arm64-v8a` BakaSU manager APK from the `bakasu-los<lineage>` GitHub Release. The manifest records source commits, upstream merge status, downloaded toolchain hash/version, selected SuSFS versions and config hash. The APK is built from the same BakaSU commit as the kernel. Back up `boot`, then flash the zip in recovery or with `adb sideload`. NoMount is built into the kernel, but BakaSU manager control of its driver has not been verified here.

> **Updating the ROM?** A LineageOS / /e/OS OTA update replaces the `boot` partition, so the custom kernel is removed. Flash the matching zip again after each ROM update.

### 🔍 Checking the kernel after flashing

Root shell (`adb shell` then `su`, or a terminal app):

```sh
uname -r                                              # 4.9.x
cat /proc/sys/net/ipv4/tcp_congestion_control         # bbr
cat /proc/sys/net/core/default_qdisc                  # fq
cat /sys/block/zram0/comp_algorithm                   # [lz4] lzo ... zstd
cat /proc/net/ip_tables_targets | grep TTL            # TTL
cat /proc/net/ip6_tables_targets | grep HL            # HL
cat /sys/module/workqueue/parameters/power_efficient  # Y
dmesg | grep -iE "nomount|baseband|susfs" | head      # NoMount, Baseband Guard, SuSFS lines
ls /proc/self/ns                                      # user net pid uts ipc ... (Droidspaces)
```

Use the BakaSU manager and verify its supported features; NoMount manager integration has not been tested. Then check Wi-Fi, mobile data and calls, camera, Bluetooth, fingerprint, audio, charging and overnight battery drain. If something is wrong, save the logs right after reproducing it: `dmesg > /sdcard/dmesg.txt` and `logcat -b all -d > /sdcard/logcat.txt`.

### ↩️ Restore the stock kernel

```sh
su -c rm -rf /data/adb/*        # remove root data first
adb reboot bootloader
fastboot flash boot stock_boot.img
fastboot reboot
```

---

## ⚙️ How the Build Works

The workflow lives in [`.github/workflows/build.yml`](.github/workflows/build.yml):

```
check  ──►  build (dipper)  ──►  release
```

1. **check**
   - Picks the kernel branch: among the `lineage-<version>[-suffix]` branches of the Coconutat tree, the highest LineageOS version first, and for the same version the most recently updated branch. A branch is kept only if it contains SuSFS, its inline hooks and the shared SDM845 configs.
2. **build** (currently `dipper` only)
   - Clones the selected Coconutat SDM845 kernel branch.
   - Fetches the matching `lineage-<version>` branch from LineageOS and merges upstream commits missing from Coconutat when the histories share an ancestor and Git can merge them cleanly. If the branch or common history is unavailable, or changes conflict, it warns and builds the Coconutat branch unchanged; fetch failures stop the build. The manifest records both source commits and the merge outcome.
   - Downloads **AOSP Clang r547379**, the toolchain recommended by the kernel's author.
   - Restores/saves a `ccache` cache keyed by runner, toolchain, device, branch and kernel commit (5 GiB maximum); cache misses compile normally.
   - Installs BakaSU.
   - Applies the selected SuSFS port mode and enables Baseband Guard, NoMount, Droidspaces, TCP BBR + `fq` as default and the [optimizations](#-optimizations). It uses Coconutat's Baseband Guard and NoMount sync scripts when present; older branches use the upstream setup scripts.
   - Packages like Coconutat: osm0sis AnyKernel3 + the tree's own `tools/AnyKernel3_sh/anykernel.sh`, with both `Image.gz` and `Image.gz-dtb`. AnyKernel3 flashes `Image.gz` and **keeps the DTB of your ROM's `boot.img`**. The zip is guarded to install on the Mi 8 (`dipper`) only.
   - Writes `build-info-dipper.json` with kernel/root/module/packaging revisions, toolchain hash/version, config hash and build options, then generates `SHA256SUMS` for the run artifacts.
3. **release** — finds the successful BakaSU manager workflow run for the exact BakaSU commit used in the kernel, verifies the arm64-v8a APK version code matches the kernel driver's version code, regenerates checksums including the APK, then publishes/replaces `bakasu-los<lineage>` with the kernel zip, config, build manifest, checksums and matching manager APK.

### Schedule

| Trigger | Behaviour |
|---|---|
| Manual (`Run workflow`) | Builds BakaSU; you can pick a kernel branch, choose the SuSFS version, toggle KPM and choose whether to publish the release |

There is no scheduled build.

A manual run with `publish` enabled for a LineageOS version that is already released **replaces** that release (useful to pick up kernel updates).

### Pre-commit checks

Install the hooks locally with `pipx install pre-commit`, then run `pre-commit install` from the repository root. Hooks will run automatically before each commit; run `pre-commit run --all-files` to check the whole repository. After enabling the pre-commit.ci GitHub App for the repository, its check will run on pull requests.

The secret scanner uses `.secrets.baseline` for reviewed findings. Investigate new findings and only baseline them after confirming they are not credentials.

---

## 🚀 Using This Repository (forks)

1. Fork the repository.
2. Go to **Settings → Actions → General** and make sure Actions are enabled. **Read and write** workflow permissions are needed to publish BakaSU releases.
3. Create a token that can read workflow artifacts from `Baka-SU/BakaSU`. If Baka-SU is not selectable for a fine-grained token, try a classic token with only the `public_repo` scope (leave the broader `repo` scope unchecked). The workflow tests artifact download access before starting the kernel build; if GitHub rejects that scope, don’t broaden it to `repo` unless you accept its wider permissions.
4. In your fork, go to **Settings → Secrets and variables → Actions**, create the repository secret `BAKASU_ACTIONS_TOKEN`, and set its value to that token. The release workflow needs it to download the matching manager artifact.
5. Run **Build Xiaomi SDM845 Kernels with BakaSU** manually. Builds publish a release by default.

### Manual run options

| Input | Default | Description |
|---|---|---|
| `kernel_branch` | *(latest LineageOS with SuSFS)* | Force a branch of the Coconutat kernel tree (e.g. `lineage-22.2-ReSukiSU`); its matching LineageOS upstream branch is merged when possible |
| `susfs` | `tree` | `tree` verifies and preserves the selected branch's integrated port and 4.9 adaptations; `port` migrates to `SUSFS_PORT_REF`. The base and target refs are independently pinned and may differ; the selected refs and resulting version are recorded in build metadata |
| `kpm` | `false` | Enable `CONFIG_KPM` (experimental on 4.9 kernels) |
| `publish` | `true` | Publish or replace the BakaSU GitHub Release |

---

## 🫥 SuSFS ports

The current Coconutat branch, [`lineage-22.2-BakaSU`](https://github.com/Coconutat/android_kernel_xiaomi_sdm845_lineageos_Exp/blob/lineage-22.2-BakaSU/include/linux/susfs.h), includes SuSFS **v2.4.0**. `SUSFS_BASE_REF` identifies the 4.9 snapshot verified against Coconutat's integrated tree; `SUSFS_PORT_REF` identifies the external snapshot selected by `susfs: port`. Both currently point to [`9cf4a5c`](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd/commit/9cf4a5cf8598f4ed0cb4ecf3513702eaf0d32a4b), so `tree` and `port` currently use the same patch baseline. Keep the refs separate: a future Coconutat update and a newer external port can make them differ.

Coconutat also made documented 4.9 adaptations in `fs/stat.c` and `fs/proc/task_mmu.c`; `tree` verifies the baseline and keeps those changes. `port` migrates from the verified base to the pinned target, handling files added or removed between snapshots and preserving Coconutat's 4.9 `getattr` adaptation while adding the target's OpenRedirect readlink hook. The original tree version, final version and selected port commit are recorded in build metadata.

What changes for you, with the **susfs4ksu** module (sidex15):

| | v2.3.0 | v2.4.0 |
|---|---|---|
| Who cannot see the *sus paths* | Apps root is unmounted for | **Every app** (uid 10000–19999), except the ones you allow |
| Allow an app to see them | — | **sus_path uid filter** (new command `CMD_SUSFS_SET_SUS_PATH_UID_FILTER`): a list of package names |
| After an app is reinstalled | — | Its new uid is picked up automatically (when `packages.list` is rewritten) |

The workflow leaves BakaSU's setup-provided integration unchanged; manager-side support for every v2.4.0 feature should be confirmed with BakaSU. Root processes (`su`) always see everything.

---

## 🛠️ Troubleshooting

| Problem | What to do |
|---|---|
| Build fails with "the selected Coconutat branch is not at SUSFS_BASE_REF" or a base-port mismatch | The selected branch differs from the pinned base snapshot. Choose a matching Coconutat branch, or review its SuSFS changes before updating `SUSFS_BASE_REF` and the compatibility checks |
| SuSFS problem (an app no longer sees a file it needs, detection) | Try `susfs` = `tree` to use the selected branch unchanged |
| Build fails in *Install BakaSU* with "hook … missing" | The kernel tree changed its SuSFS hooks — check the Coconutat repo, or pin an older `kernel_branch` |
| `::warning` about a Droidspaces patch being skipped | Expected on 4.9 — the upstream fix doesn't fit this tree; the build continues with the Droidspaces configs enabled (see the Droidspaces note above) |
| Droidspaces greys out `--cpus` | Expected: the CPU limit needs `CONFIG_CFS_BANDWIDTH`, which Qualcomm's WALT scheduler excludes on this kernel. Memory/swap limits work |
| Build fails with `… missing from the final config` | A config this builder relies on was dropped by Kconfig — check the *Optimizations* lines of the *Extra features* step |
| Bootloop after flashing on crDroid or another non-LineageOS ROM | Expected: this LineageOS kernel does not boot on crDroid-family ROMs. Restore your `boot` backup |
| Build fails in *Extra features* (Baseband Guard / NoMount setup) | Check `build-<device>.log` in the run artifacts; a sync or fallback setup script failed to download sources or integrate a module |
| The device build fails | Check `build-dipper.log` in the run artifacts |
| Build fails with KPM errors | Re-run manually with `kpm` disabled |
| *check* fails with "No LineageOS branch with SuSFS found" | The Coconutat tree changed its branch layout — run manually with `kernel_branch` set |
| Zip refuses to install ("unsupported device") | You flashed the wrong device's zip — pick the one whose codename matches your phone, and make sure your ROM matches the LineageOS version of the release |
| Device stuck on boot logo, or reboots straight to fastboot | Restore the stock `boot.img`. The last kernel log is kept in RAM: boot into TWRP right away and get `/sys/fs/pstore/console-ramoops-0` (e.g. `adb pull /sys/fs/pstore/`), then open an issue with it |
| Boots, but no Wi-Fi / mobile network / camera | Almost always a module conflict — see [Coming from another root solution?](#️-coming-from-another-root-solution) below |
| Root gone after a ROM update | Normal: OTA updates replace `boot`. Flash the zip again |
| Build fails with "fq is not the default qdisc" | The `NET_SCH_DEFAULT` backport no longer applies to the kernel tree — check the *TCP BBR + fq* lines of the *Extra features* step |

### ⚠️ Coming from another root solution?

If you previously used **Magisk, APatch, KernelSU, SukiSU or ReSukiSU**, review BakaSU's migration guidance and remove incompatible modules before switching.

---

## 🙏 Credits & Acknowledgments

This project relies on the incredible work of the following open-source projects and developers:

* **[Coconutat](https://github.com/Coconutat/android_kernel_xiaomi_sdm845_lineageos_Exp)** — For the Xiaomi SDM845 LineageOS kernel tree with SuSFS already integrated (`lineage-*` branches).
* **[LineageOS](https://github.com/LineageOS/android_kernel_xiaomi_sdm845)** — For the original Xiaomi SDM845 kernel source and device support.
* **[/e/OS](https://e.foundation/)** — For the de-Googled Android 15 builds.
* **[BakaSU](https://github.com/Baka-SU/BakaSU)** — For the default kernel-based root solution.
* **[riarumoda](https://github.com/riarumoda/perf_neon-builder)** — For perf_neon-builder, whose feature integration (Baseband Guard, NoMount, Droidspaces) this build reuses.
* **[osm0sis](https://github.com/osm0sis/AnyKernel3)** — For AnyKernel3.
* **[simonpunk](https://gitlab.com/simonpunk/susfs4ksu)** — For SuSFS.
* **[vc-teahouse](https://github.com/vc-teahouse/Baseband-guard)** — For Baseband Guard.
* **[maxsteeel](https://github.com/maxsteeel/nomount)** — For NoMount.
* **[ravindu644](https://github.com/ravindu644/Droidspaces-OSS)** — For Droidspaces.
* **[JackA1ltman](https://github.com/JackA1ltman/NonGKI_Kernel_Build_2nd)** — For the non-GKI SuSFS work the kernel tree builds on.
* **[AOSP](https://android.googlesource.com/platform/prebuilts/clang/host/linux-x86/)** — For the Clang toolchain.
* **[tiann/KernelSU](https://github.com/tiann/KernelSU)** — The upstream project BakaSU is based on.

## 📄 License

Kernel sources are licensed under **GPL-2.0**. See each upstream project for its own license.
