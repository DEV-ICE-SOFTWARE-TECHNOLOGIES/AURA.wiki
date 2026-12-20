> **Live Interactive Wiki Portal:** https://dev-ice-software-technologies.github.io/AURA/wiki.html
> **Auto-synced from:** \docs/WIKI.md\ (Phases 1-26)

# DEV-ICE AURA — Developer & Architecture Wiki

> **AURA** (*All-in-One Universal Runtime for Android*) is a 100% clean-room Pure-Rust unified root manager, graphics runtime, and universal installer adhering strictly to the **IBM Design Language (Carbon v11)**. Dual-licensed under **MIT / Apache-2.0**. Inspired by amarullz's AROMA Installer.

---

## Architecture Overview

AURA splits cleanly into twelve modular Rust crates plus minimal zero-bloat Android bridge/trigger helpers and reusable CI packaging:

| Crate / Directory | Responsibility |
| --- | --- |
| `crates/aura-core` | OS-free (`wasm32`-ready) IBM Carbon v11 UI engine, grouped Hamburger SideNav (`☰ AURA`, zero bottom bar, overlay drawer in portrait + docked sidebar in landscape/tablet), 4-mode `NavTransitionEngine` (`KineticFlight \| CarbonPulse \| DeckSwing \| Instant`), typed `SettingSchema`, compact binary GPU `DisplayList`, 4 IBM themes, 9-chapter procedural Kinetic Canvas, 48 kHz IBM Sonic Brand synth, 4-Step Universal Installer state machine, embedded IBM Plex TTFs |
| `crates/aura-root` | Unified Root Engine: backend auto-probing & adapters (`magisk`, `kernelsu`, `apatch`, `recovery`), `/data/adb/modules/*` manager, Zero-Fork `sources.json` validator, authoritative KMI parser, `ZeroizingSecret` APatch SuperKey manager, Bootloop-Guard & snapshot rollback, `aurad` IPC protocol, 6-phase atomic `takeover`, OS-free `boot_img_core` (v0–v4 + `newc` CPIO), Pure-Rust `ota_range` (`CrAU` `payload.bin` HTTP-Range extractor), and native `boot_patch` pipeline |
| `crates/aura-pkg` | Pure-Rust ZIP engine (`aura pack --ci`), Zip-Slip path guard, SHA-256 + Ed25519 signing/verification, standard Magisk/KSU `module.prop` auto-wrapper, Online Hub registry validator (`aura registry validate`), atomic `/data/adb/modules_update` staging |
| `crates/aura-platform` | Android 10–17 `AndroidBridgeDisplay`, pure-Rust Linux `DRM/KMS` Atomic + Legacy + `fbdev` Recovery backend, `evdev` MT Type-B + RAII `EVIOCGRAB`, conflict-free `HardwareKeyArbitrator`, native atomic PNG `screenshot` pipeline, Direct-ALSA / AERA audio & tactile haptics, live device telemetry |
| `crates/aura-webui` | Optional loopback-only (`127.0.0.1:<port>`, default OFF) Pure-Rust HTTP/1.1 Localhost WebUI with 256-bit CSPRNG `0600` Bearer token, strict `Host`/`Origin`/`Sec-Fetch-Site` DNS-rebinding & CSRF guards, and typed `/api/v1/rpc` bridge to `aurad` |
| `crates/aura-super` | Pure-Rust Android `super` (`liblp` v10.0–10.2) parser/serializer, asymmetric A/B slot sizer, honest pre-flight scanner (`EROFS`/`shared_blocks`/VAB), and clean-room RO2RW & DFE pipeline (`BuildOnly` default, `DirectFlash` gated by backup SHA-256 + unmount + `PhysicalInputGate`, `fstab`/`vbmeta` patchers) |
| `crates/aura-recovery` | Pure-Rust donor recovery converter (TWRP / OrangeFox / PBRP / Lineage → AURA Recovery) preserving `/sbin/recovery_legacy`, FBE `prepdecrypt`/Keymint HALs, and auto-injecting `/etc/aura/seamless.pub` |
| `crates/aura-term` | OS-free Pure-Rust VT100/ANSI/TrueColor terminal emulator, dirty-row RLE encoder (`OP_DRAW_TERMINAL_GRID` `0x0C`), Zero-Trust privilege profiles (`ContainerUser`/`HostRoot`/`RecoveryEmergency`), Rich-Blocks, Carbon OSK, and mockable PTY backend |
| `crates/aura-linux` | Honest kernel/hardware capability scanner (`aura linux probe`), declarative `registry/linux-profiles.json`, loop/LUKS2 snapshots, 3 native modes (`SideBySide`, `SeamlessSoftBoot`, `AbSlotColdBoot`), and AURA-in-Linux guest bridge |
| `crates/aura-fs` | OS-free Pure-Rust VFS across 5 storage worlds (`user://`..`aura-peer://`), traversal/Zip-Slip guard, SHA-256 pause/resume Transfer Queue, EROFS/SELinux/FBE guards, and viewer detector |
| `crates/aura-cli` | Single static ARM64 / x86_64 binary (`aura run\|render\|screenshot\|pack\|registry\|inspect\|verify\|daemon\|takeover\|root\|seamless\|super\|recovery\|slot\|term\|linux\|fs\|desk\|ghost\|sentinel\|automation\|dev watch\|dna\|rescue-stream\|medic\|blackbox\|webui`) |
| `crates/aura-wasm` | Pure-Rust `wasm32-unknown-unknown` browser simulator, Localhost WebUI frontend, and in-RAM WebPatcher + OTA Range extractor (zero Emscripten) |
| `action/` | Reusable GitHub Action (`DEV-ICE-SOFTWARE-TECHNOLOGIES/AURA/action@main`) for automated dual-mode ZIP packaging, SHA-256/Ed25519 signing, and Online Hub publishing |
| `android-bridge/` | Minimal `AuraBridge.dex` executing DisplayLists on Android HWUI Skia/Vulkan @ 120 Hz + 8-voice `USAGE_MEDIA` AudioTrack mixer |
| `android-trigger/` | Zero-UI launcher stub (`Theme.NoDisplay`, `dev.ice.aura.trigger`) sending strictly `OpenGui` to `/data/adb/aura/aurad.sock` |
| `registry/sources.json` | Zero-Fork declarative upstream root manifest (7 methods, SHA-256 / `EM_AARCH64` / APK verification rules) |
| `docs/AURA-ROOT-AIO-PACKAGING.md` | [`AURA-SU`](https://github.com/DEV-ICE-SOFTWARE-TECHNOLOGIES/AURA-SU) Pure-AURA Universal Root AIO integration & optional external GPLv3 wrapper boundary |

---

## Unified Root Manager (`Root` Tab & Dynamic `SettingSchema`)

AURA renders a capability-driven `Root` tab inside the grouped IBM Carbon SideNav (`Overview | Installer | Root | Modules | Terminal | Linux | Files | Desk Instrument | Slots & Storage | Recovery & Seamless | Security & Hardware | System`) using the exact same IBM Carbon cards, badges, toggles, selectors, app lists, and confirmation modals:

- **Magisk & Forks (`magisk`, `kitsune_mask`, `magisk_alpha`, `magisk_canary`):** `magisk.zygisk`, `magisk.denylist.enforce`, `magisk.denylist.apps`, `magisk.mnt_ns`, `magisk.multiuser`, `magisk.backup.sha1`, plus `magisk.sulist` & `magisk.magiskhide` gated strictly to detected **Kitsune Mask**.
- **KernelSU & Forks (`kernelsu_official`, `kernelsu_next`, `sukisu_ultra`):** `ksu.default_unmount`, `ksu.mount_mode` (`OverlayFS` / `MagicMount` / `Metamodule`), `ksu.app_profiles` (UID/GID/Caps/SELinux/Namespace), plus dynamic **`ksu.susfs.*`** controls gated strictly to active kernel/`ksud` SUSFS probing.
- **APatch (`KernelPatch`):** FBE-guarded `apatch.superkey` rotation (`0600` under `/data/adb/aura/apatch.key`, masked `Ab****9K` preview, never plaintext), `.kpm` load/unload/embed, `apatch.exclude_list`, `apatch.daemon_enabled`, and `apatch.kp_embed`.
- **Custom Recovery (`CustomRecovery`):** Booted-only daemon controls are cleanly locked and marked `BOOTMODE ONLY`, while offline module management, snapshot restore, and the native **Boot Image Patcher & A/B Slot** group remain 100 % active.

> **Localhost WebUI (`aura-webui`, Phase 4):** Active and controllable directly from the `System` tab or `aura webui start|stop|status|rotate-token|serve`. Default OFF, strictly bound to `127.0.0.1:<port>`, protected by a 256-bit CSPRNG token (`0600 root:root` under `/data/adb/aura/webui.token`) and strict `Host`/`Origin`/`Sec-Fetch-Site` DNS-rebinding & CSRF guards. Marked `BOOTMODE ONLY` in Custom Recovery.

---

## `aurad` Daemon, Zero-Trust IPC & `AuraTrigger` Stub

- **Socket:** `/data/adb/aura/aurad.sock` (`0750` parent dir, `0660` socket, length-prefixed `[u32 BE len][UTF-8 JSON]`, `protocol_version = 1`, `4 MiB` max frame).
- **Zero-Trust Peer Authentication:**
  - `uid == 0` (via Linux kernel `SO_PEERCRED`): Full access (`Ping`, `GetStatus`, `GetSettingsSchema`, `ApplySetting`, `ListModules`, `RunTakeover`, `RunSelfTest`, `InspectBootTarget`, `PatchBootImage`, `ListSnapshots`, `RestoreSnapshot`, `OpenGui`).
  - `dev.ice.aura.trigger` (`uid >= 10000`): Mapped via `/data/system/packages.list` AND verified against the pinned APK V2 signing certificate SHA-256 (`/data/adb/aura/trigger.cert.sha256`). Strictly restricted to **`IpcRequest::OpenGui`** (all privileged opcodes return `EACCES`).
  - All other peers are dropped immediately with zero bytes written.

---

## Atomic 6-Phase Full-Takeover & Bootloop-Guard

`aura takeover` executes the same deterministic 6-phase flow for fresh installs, existing Magisk/KSU/APatch setups, and updates:

1. **Pre-Flight & Probe:** Verifies `euid == 0`, `/data/adb`, root backend, and legacy `/data/adb/modules/dev.ice.aura`.
2. **Snapshot Backup:** Saves `/data/adb/aura/snapshots/<id>/` (preserving modules, `magisk.db`, KSU allowlist, APatch `package_config` without duplicating SuperKeys).
3. **Atomic Staging:** Stages canonical `/data/adb/modules/aura/` (`id=aura`, `aura.sha256` manifest, `0755` binaries/scripts, `0644` `AuraTrigger.apk`), swaps atomically, and removes legacy `dev.ice.aura`.
4. **`aurad` Hot-Reload:** Restarts `aurad` and waits up to 5 s for `Ping` readiness.
5. **Mandatory 4-Gate Self-Test:** Verifies (1) `aurad` `euid == 0`, (2) staged files + permissions + `sh -n` + `aura.sha256`, (3) `SO_PEERCRED` + cert pinning + `OpenGui`-only stub gating, and (4) active `RootBackend` `SettingSchema` + `/data/adb/modules/aura` R/W. **Any failure triggers automatic snapshot rollback before touching legacy managers.**
6. **Legacy Manager Cleanup:** Uninstalls legacy manager APKs across Android users, suppresses Magisk `stub.apk`, and records `/data/adb/aura/state.json`.

**Bootloop-Guard (`post-fs-data.sh` / `service.sh`):** Tracks boot attempts via `aura root boot-guard`. Three consecutive failed boots before `sys.boot_completed=1` automatically trigger Safe-Mode rollback.

---

## Native Boot-Patcher Pipeline & Recovery Parity

`aura-root::boot_patch` provides 100 % parity between **Custom Recovery (DRM/KMS)** and **Booted Android (`SurfaceControl`)** with strict per-method partition dispatch (never global `BLOCK=auto`):

- **Magisk & Forks:** Targets `init_boot<slot>` if present else `boot<slot>`; staging directory strictly outside `/dev/tmp` (`/data/adb/aura/work` in Android, `/tmp/aura-work` in Recovery); suppresses `stub.apk`.
- **KernelSU & Forks (LKM):** Enforces `aarch64`, extracts authoritative KMI (`androidNN-X.Y`) from `boot<slot>` kernel binary (`Linux version ...`, fallback `ksud boot-info current-kmi` → `uname -r` → `/vendor/lib/modules/*.ko` `vermagic=`), requires GKI 2.0 + verified `EM_AARCH64` `<kmi>_kernelsu.ko` before any write.
- **APatch (`KernelPatch`):** **Hard assertion `boot` ONLY** (`ApatchBootOnlyViolation` on any `*init_boot*` target or input), validates SuperKey (`8..=63` ASCII alnum, letter + digit, no placeholders) in `ZeroizingSecret`, probes `CONFIG_KALLSYMS` (`kptools -f`), checks `kptools -p` exit status AND non-zero output size directly before repack/flash, and wipes temporary keys.
- **A/B Inactive Slot & `openrecoveryscript` Handover:** `--slot inactive` targets the opposite OTA slot (`_a` ↔ `_b`) safely; `--ors-handover` writes `/cache/recovery/openrecoveryscript` when live block writes are denied.
- **Official Pure-AURA Universal Root AIO (`AURA-SU`):** https://github.com/DEV-ICE-SOFTWARE-TECHNOLOGIES/AURA-SU (MIT OR Apache-2.0, zero AnyKernel3, stages verified payloads under `/data/adb/aura/su/payloads/`). See [docs/AURA-ROOT-AIO-PACKAGING.md](https://github.com/DEV-ICE-SOFTWARE-TECHNOLOGIES/AURA/blob/main/docs/AURA-ROOT-AIO-PACKAGING.md).

---

## Rendering Pipelines

### Android 10–17 (120 Hz GPU DisplayList)
In booted Android OS (`BOOTMODE=true` in Magisk/KernelSU/APatch or `su` shell), `aura run` launches the embedded `AuraBridge.dex` via `/system/bin/app_process64`:
- Streams a compact **~1.1 KB/frame** 11-opcode binary vector DisplayList over stdin/stdout pipes.
- Executes vector commands directly on Android's HWUI GPU pipeline (`Surface.lockHardwareCanvas()`, Skia Vulkan/GLES).
- Requests native panel refresh rate via `SurfaceControl.Transaction.setFrameRate(120f)` and loads the 4 embedded official IBM Plex TrueType fonts.
- Exits cleanly with `System.exit(0)` so Magisk/KSU/APatch module installs finish with zero hangs.

### Custom Recovery (Pure-Rust DRM/KMS Atomic + fbdev)
Inside Custom Recovery (AERA, OrangeFox, TWRP, Lineage Recovery), `aura run` automatically activates `RecoveryDisplay`:
- Probes `/dev/dri/card0` using zero-C-dependency Linux DRM ioctls (`DRM_CLIENT_CAP_UNIVERSAL_PLANES` + `DRM_CLIENT_CAP_ATOMIC`), ranking physical panels (`DSI` > `eDP`/`DPI`/`LVDS` > `DP`/`HDMI`) ahead of virtual/writeback connectors.
- Inspects primary plane FourCC formats (`ABGR8888`/`XBGR8888` zero-swap fast path or RB-swap `ARGB8888`/`XRGB8888`).
- Allocates double-buffered DRM Dumb Buffers for tear-free scanout (~70 FPS @ `1440×3120` on Pixel 7 Pro) and falls back to legacy `SETCRTC` and `/dev/graphics/fb0`.

---

## Hardware Controls, Key Arbitrator & Native Screenshots

- **Conflict-Free `HardwareKeyArbitrator` (`crates/aura-platform/src/key_arbitrator.rs`):**
  - **Volume Up / Down (`KEY_VOLUMEUP` / `KEY_VOLUMEDOWN`)**: Adjusts real hardware media volume (15/25/100 steps) with smooth hold-repeat (`340ms` initial / `38ms` repeat) after an `80ms` chord-disambiguation window.
  - **Power Button (`KEY_POWER`, single short press)**: Toggles the playful **IBM Kinetic Screensaver** ON and OFF cleanly in both Android and Recovery without exiting AURA or sleeping Android.
  - **Native AURA Screenshot (`Power + Vol-` short chord, `< 600 ms`)**: Captures the live framebuffer atomically in Pure Rust to `/sdcard/Pictures/AURA/AURA_YYYYMMDD_HHMMSS.png` (or `/tmp/aura_screenshots/` in Recovery / FBE-locked state) with a subtle Carbon capture flash.
  - **5-Second Hardware Kill-Switch (`Power + Vol-` held `>= 5000 ms`)**: Cleanly separated from the `< 600 ms` screenshot chord; aborts active sessions immediately.
  - **Hardware Key Navigation (`KeyNavMode`)**: Auto-activates only on touchless Recovery devices, or via conscious `Vol+ + Vol-` hold (`>= 1500 ms`, showing `KEY NAV ACTIVE · HOLD VOL+ & VOL- TO EXIT`). Screenshots and Kill-Switch remain active in `KeyNavMode`.
- **Exit Confirmation Modal**: Tapping the top-right IBM Carbon Exit icon opens a danger confirmation modal blocking background taps so accidental touches never abort an active session.

---

## Seamless & Zero-Trust Security Layer (Phase 9)

- **3-Tier Escalation Model (`crates/aura-core/src/seamless.rs`):**
  - **Path A — Live A/B (`ANDROID · 120 HZ`):** Zero-interruption inactive-slot flashing, root patching, module staging, and RO2RW while Android remains interactive.
  - **Path B — RAM Soft-Recovery (`RAM-RECOVERY · ISOLATED`):** Controlled userspace evacuation (`surfaceflinger`, `zygote`, `zygote64`, `vold`) via SHA-256 self-checked anonymous `memfd_create` + `F_ADD_SEALS` (`F_SEAL_WRITE | F_SEAL_SHRINK | F_SEAL_GROW | F_SEAL_SEAL`) + `execveat(..., AT_EMPTY_PATH)` → `pivot_root` into RAM → DRM/KMS Atomic (~70 FPS). Automatically disabled when **`Strict Mode`** (`aura.seamless.strict_mode`) is ON.
  - **Path C — Native AURA Recovery (`NATIVE RECOVERY · OFFLINE`):** Ed25519-signed state handoff (`/metadata/aura/handoff.toml`) and strictly typed offline job queue (`/metadata/aura/queue.toml`, zero arbitrary shell scripting).
- **Kinetic Curtain Protocol & Trust Bar:**
  - Symmetric UI parting → saves `(chapter_id, t_phase_ms)` checkpoint of the 9-Chapter Kinetic Canvas → controlled `~120 ms` Carbon Gray 100 (`#161616`) Micro-Dip → atomic DRM/evdev handover (`< 50 ms`) → seamless resume from the exact phase.
  - Permanent, non-spoofable **Trust Bar** pinned directly beneath the top header (`ANDROID · 120 HZ` | `RAM-RECOVERY · ISOLATED` | `NATIVE RECOVERY · OFFLINE`), remaining visible even during the Kinetic Curtain Micro-Dip.
- **Zero-Trust Hardening (`crates/aura-platform/src/seamless/`, `crates/aura-root/src/seamless/`):**
  - **`PhysicalInputGate` (`input_gate.rs`):** Reads Linux `evdev` identity (`EVIOCGID`, `EVIOCGNAME`, `EVIOCGPHYS`, sysfs path), grabs exclusively with `EVIOCGRAB`, rejects `uinput`, `BUS_VIRTUAL`, empty `phys`, and `/sys/devices/virtual/input/*`, and binds every `ConfirmToken` cryptographically to the target `job_digest`.
  - **Ed25519 Handoff & Anti-Replay (`handoff.rs`):** Private key `0600` under `/data/adb/aura/seamless.key`, pinned public key under `/etc/aura/seamless.pub`, monotonic nonce counter (`/data/adb/aura/seamless.nonce`), SHA-256 verification of `queue.toml`, and immediate one-time deletion on consume.
  - **Append-Only Audit Log:** Synced JSONL records (`sync_data()`, mode `0600`) under `/data/adb/aura/audit.jsonl`, surfaced in both the `System` and `Recovery & Seamless` tabs and via `aura seamless audit`.
  - **5-Second Hardware Kill-Switch:** `Power + Vol-` held `>= 5000 ms` via `HardwareKeyArbitrator` releases hardware grabs and aborts Path B cleanly back to Android.

---

## Dynamic Partitions (`aura-super`), Donor Recovery (`aura-recovery`) & A/B Dual-Boot Slots

- **Dynamic Partitions (`crates/aura-super`):** Pure-Rust `liblp` v10.0–10.2 parser/serializer with overflow-safe bounds checks, asymmetric A/B slot sizer, honest preflight scanner (`EROFS`/`shared_blocks`/VAB), and clean-room RO2RW & DFE pipeline (`BuildOnly` default; `DirectFlash` gated by backup SHA-256 + unmount + `PhysicalInputGate`, `fstab`/`vbmeta` patchers). Backup/restore validates `backup_id` strictly against traversal.
- **Donor Recovery Converter (`crates/aura-recovery`):** Converts donor recoveries (**TWRP / OrangeFox / PBRP / Lineage**) to AURA Recovery while preserving `/sbin/recovery_legacy`, FBE `prepdecrypt`/Keymint HALs, and auto-injecting `/etc/aura/seamless.pub`.
- **A/B Dual-Boot Slots & Shared-Root (`aura-root::slots`):** Android BCB (`BOOT_CTRL_MAGIC` + CRC32), `Try-Once` slot switching with Virtual-A/B merge guard, Shared-Root backing store (`/metadata/aura/aura_shared.img`), slot-scoped module routing (`Shared | Slot A | Slot B`), and 3-fail cross-slot Bootloop-Guard rescue.

---

## Workspace Suite: Terminal, Linux & 5-World Files VFS

- **AURA Terminal (`crates/aura-term`):** OS-free Pure-Rust VT100/ANSI/TrueColor emulator, dirty-row RLE encoder (`OP_DRAW_TERMINAL_GRID` `0x0C`), privilege profiles (`ContainerUser`, `HostRoot`, `RecoveryEmergency`), Rich-Blocks, and Carbon OSK.
- **AURA Linux (`crates/aura-linux`):** Honest kernel/hardware capability scanner (`aura linux probe`), declarative `registry/linux-profiles.json`, loop/LUKS2 snapshots, 3 native modes (`SideBySide`, `SeamlessSoftBoot`, `AbSlotColdBoot`), and AURA-in-Linux host bridge.
- **AURA Files (`crates/aura-fs`):** OS-free VFS across 5 storage worlds (`user://`..`aura-peer://`), path-traversal/Zip-Slip guards, SHA-256 pause/resume Transfer Queue, EROFS/SELinux/FBE guards, and viewer detector.

---

## Waves 4–7 Next-Gen Innovations (`PLAN2.md`)

- **AURA Desk Instrument (`desk_instrument.rs`, `desk_daemon.rs`):** OEM-/HyperOS-independent Always-On & Dock telemetry mode powered by live IBM Carbon oscilloscopes (CPU cluster % & true `V × A` Watt trace), 3 configurable layouts (`Telemetry Deck`, `Minimal Clock + Watt`, `Kinetic Art + Strip`), deterministic 60-second OLED burn-in pixel shift, night dimming, and auto-restoring `DreamService` bypass (`settings get/put secure screensaver_enabled`, restores `"0"` if previously unset).
- **AURA Ghost (`ghost.rs`, `ghost_probe.rs`):** Read-only `setns(CLONE_NEWNS)` target-app mount-namespace stealth auditor scanning `/proc/mounts`, `/proc/self/maps`, suspicious props, `/data/adb`, and `su` visibility, paired with 1-tap remediation mapping per active root variant (Magisk DenyList, Kitsune SuList, KernelSU/SukiSU SUSFS, APatch Exclude).
- **AURA Sentinel (`sentinel.rs`, `sentinel_hw.rs`):**
  - *Hardware Bypass Charging:* `sysfs` node prober (`input_suspend`, `charging_enabled`, `battery_charging_enabled`, `charge_control_limit`) with hysteresis smart-limit (e.g. stop 80% / resume 75%) and Dock/Desktop auto-mode.
  - *Zero-VPN Second-0 Early-Boot Firewall:* Atomic `nftables` (comment-sanitized, loopback `lo` exempt) + `iptables`/`ip6tables` fallback loaded from `0600` non-symlink files in `post-fs-data.sh` — 0% Android VPN slot consumed.
  - *USB Port Lockdown & Hardware Duress Boot:* Cuts USB data lines while locked (PD/QC charging continues; Custom Recovery exempt) and supports secret-key clean-slot stealth boot gated by `PhysicalInputGate`.
- **ITTK TOML Automations (`automation.rs`):** Zero-overhead declarative Event-Condition-Action rule engine supporting `BatteryLevel` threshold operators (`<=`, `<`, `>=`, `>`, `==`, `!=`), strict schema key validation (blocks `shell`/`exec` and unknown fields), and hard cycle-depth protection (`MAX_AUTOMATION_CHAIN_DEPTH = 4`).
- **`aura dev watch` (`dev_watch.rs`):** Wireless SHA-256 delta-sync planner with `--try-once-reboot` safety and live `dmesg`/`logcat`/`aurad` crash-severity log classifier.
- **AURA DNA & Time Machine (`dna.rs`):** Deterministic `aura-state.lock.toml` lockfile, diff engine detecting added/removed/**updated** modules and settings, atomic rollback plan generator (incl. `remove_setting:`), and compact `AURA-DNA1:<hex>` QR-code device migration.
- **Broken-Screen Rescue (`rescue_stream.rs`):** Authenticated `ARSK` framed ~1.1 KB DisplayList live mirror over USB/WLAN (paired Ed25519 key or loopback Bearer token, overflow-safe parser).
- **Phone-to-Phone Medic Mode (`medic.rs`):** Host-side USB-OTG Fastboot protocol orchestrator (`Connect -> Diagnose -> Patch -> Flash & Verify`) with strict slot validation, ASCII-safe reply parsing, and mandatory `PhysicalInputGate` confirmation.
- **Blackbox Flight Recorder (`blackbox.rs`):** Correlates `pstore`/`last_kmsg` kernel panic markers with recent `audit.jsonl` actions and runs a line-preserving deterministic privacy scrubber redacting IMEIs, IPv4/`IPv4:port`, MAC addresses, `serial=`/`ro.serialno=`/`androidboot.serialno=`, `/data/user/`, and `/data/media/` paths.

---

## Declarative Package Manifest (`aura-manifest.toml`)

AURA uses a validated Schema v2 manifest (TOML or JSON) for **Systemless Modules**, **System Mod Packs**, and **Custom ROMs**:

```toml
schema_version = 2
id = "dev.ice.aura.audio_tuning"
name = "AURA Audio & Systemless Tuning"
version = "1.0.0"
author = "DEV-ICE SOFTWARE TECHNOLOGIES"
description = "Declarative systemless module with fine-grained system.prop toggles."
package_kind = "systemless-module" # systemless-module | system-mod | custom-rom
default_theme = "gray100"          # gray100 | gray90 | gray10 | white

[compat]
min_api = 30
allowed_abis = ["arm64-v8a"]
allowed_devices = []               # empty = universal, or ["cheetah", "panther"]
requires_root = true
requires_recovery = false

[[pages]]
id = "config"
kind = "checklist"
title = "Module Options"

[[pages.items]]
id = "vol_100"
title = "100-Step Precision Media Volume"
subtitle = "Writes ro.config.media_vol_steps=100 into module system.prop"
badge = "PROP"
selected = true
prop_override = "ro.config.media_vol_steps=100"
```

### Radio Groups & Selective Extraction
Set `radio_group = "profile"` on multiple items to render exclusive IBM Carbon radio buttons. Set `extract_dir = "mods/haptics"` to extract archive subtrees only when selected.

---

## CLI Reference (`aura`)

```bash
# Launch live Touch GUI (auto-detects Android 120Hz GPU vs Recovery DRM/KMS)
aura run --theme g100 --rot 0 --backend auto

# Start aurad Unix-domain socket daemon (uid=0)
aura daemon [--socket /data/adb/aura/aurad.sock] [--trigger-cert-sha256 <64-hex>]

# Run atomic 6-phase Full-Takeover + 4-gate self-test
aura takeover --source /data/adb/modules_update/aura [--dry-run] [--json]

# Unified Root Manager & Native Boot-Patcher CLI
aura root status
aura root schema [--recovery]
aura root apply <key> <value>
aura root modules <list|enable|disable|remove> [id]
aura root legacy
aura root self-test
aura root snapshots <list|restore <id|latest>>
aura root boot-guard <status|record-attempt|boot-completed>
aura root boot-inspect --method <magisk|ksu|apatch> [--slot active|inactive|_a|_b]
aura root boot-patch --method <magisk|ksu|apatch> [--slot active|inactive] [--ors-handover] [--no-flash]
aura root open-gui
aura root ping

# Seamless & Zero-Trust Security (3-Tier, Strict Mode, Handoff Verify & Audit Log)
aura seamless <status|strict-mode <on|off>|handoff-verify|audit> [--socket /data/adb/aura/aurad.sock] [--limit 20]

# Optional Localhost WebUI (127.0.0.1 only, default OFF)
aura webui <start|stop|status|rotate-token|serve> [--port 8484] [--socket /data/adb/aura/aurad.sock]

# Dynamic Partitions, Donor Recovery & A/B Dual-Boot Slots
aura super <inspect|ro2rw|dfe|backup|restore> [options]
aura recovery <inspect|convert> --in <donor.img> [--out <aura-recovery.img>] [--pubkey <hex>] [--codename <name>]
aura slot <status|switch|profile> [a|b] [--try-once]

# Workspace Suite (Terminal, Linux & 5-World Files VFS)
aura term <new|list|demo> [--profile container|root|recovery]
aura linux <probe|profiles|sysfs> [name]
aura fs <ls|inspect> [uri]

# Waves 4–7 Next-Gen CLI (Desk, Ghost, Sentinel, ITTK, Dev Watch, DNA, Rescue, Medic & Blackbox)
aura desk <start|stop|status|config>
aura ghost <scan|remediate> [--package <pkg>]
aura sentinel <status|bypass|firewall|usb-lockdown|duress>
aura automation <validate|demo> [file.toml]
aura dev watch <project_dir> [--target <ip|usb>] [--try-once-reboot]
aura dna <export|qr>
aura rescue-stream <status>
aura medic <probe>
aura blackbox <timeline|export>

# OS-free Boot Image & OTA Range CLI (matches aura-wasm WebPatcher)
aura root boot-inspect-file <boot.img|init_boot.img>
aura root boot-patch-file --input <boot.img> --out <patched.img> --method <magisk|ksu|apatch> [--superkey <key>]
aura root ota-inspect <ota.zip|payload.bin>

# Pack, CI lint/sign, Online Hub registry validate, inspect, verify, render & screenshot
aura pack templates/systemless-module --out my-module.zip
aura pack . --ci --lint-only --json
aura pack . --ci --out dist/my-mod.zip --sign-key-hex <64-hex> --json
aura registry validate --json-file registry/registry.json --tsv-file registry/registry.tsv
aura inspect my-module.zip
aura verify my-module.zip --sha256 <64-hex> --pubkey <hex> --sig <hex>
aura render --out preview.png --width 1440 --height 3120 --theme g100 --tab root
aura render --out desk.png --width 1440 --height 3120 --theme g100 --mode desk-instrument
aura screenshot --out capture.png --width 1440 --height 3120 --theme g100 --tab overview
```

---

## Magisk / KernelSU / APatch Integration

The dual-mode flashable archive **`AURA-Universal-Installer-arm64.zip`** installs the canonical module `/data/adb/modules/aura` (`id=aura`):
- **`customize.sh`**: Delegates booted installations/updates to `aura takeover --source "$MODPATH"`, atomically migrating any legacy `dev.ice.aura` module and running the 4-gate self-test.
- **`post-fs-data.sh` & `service.sh`**: Arm the 3-failure Bootloop-Guard and launch `aurad` (`uid=0`), resetting the failure counter once `sys.boot_completed=1`.
- **`action.sh`**: Sends `OpenGui` to `aurad` (falling back to `aura run`) from the Magisk / KernelSU / APatch Action button.
- **`system/app/AuraTrigger/AuraTrigger.apk`**: Minimal `Theme.NoDisplay` homescreen trigger stub with zero root execution.
- **`META-INF/com/google/android/update-binary`**: Launches the DRM/KMS Touch GUI in Custom Recovery and stages `/data/adb/modules/aura` cleanly when `/data/adb` is mounted.

---

## Official IBM Design Language Compliance

AURA enforces strict **IBM Design Language / Carbon v11** fidelity:
- **4 Official Themes Only**: `Gray 100` (`#161616`), `Gray 90` (`#262626`), `Gray 10` (`#F4F4F4`), and `White` (`#FFFFFF`).
- **Geometry**: Strict `0px` sharp architectural corners, 8dp mini-unit grid, `3dp` `IBM Blue 60` (`#0F62FE`) selection rails, `IBM Red 60` (`#DA1E28`) danger accents.
- **Typography**: Embedded official **IBM Plex Sans** (Light, Regular, Medium) and **IBM Plex Mono**.
- **Motion & Sound**: IBM Productive & Expressive easing curves paired with clean-room IBM Sonic Brand polyphonic audio cues.
