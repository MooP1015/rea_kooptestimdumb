# homelab: house device teardown hub

Inventory everything in the house, figure out how each thing works, strip the
bloat/telemetry/ads, and replace firmware where a real community path exists.
Built inside REA so firmware and Android work runs through REA's existing tools.

Only devices we own. Only established, public tooling. Brick risk is on us.

## Layout

| Path                    | What                                                                                      |
| ----------------------- | ----------------------------------------------------------------------------------------- |
| `inventory.yaml`        | Every device, one entry. Source of truth.                                                 |
| `feasibility-matrix.md` | Per platform: debloat path, custom firmware path, risk.                                   |
| `devices/<id>.md`       | Per-device notes. Copy `devices/_TEMPLATE.md`.                                            |
| `playbooks/`            | Repeatable procedures (Android TV debloat, OpenWrt, Tuya/ESP flashing, network blocking). |
| `dumps/`                | Local-only firmware dumps and extraction output. Git-ignored.                             |

## Workflow per device

1. **Identify.** Add to `inventory.yaml`: exact model, hardware revision, current firmware, SoC if known.
2. **Recon.** Create `devices/<id>.md`. FCC ID lookup (fccid.io) for board photos and SoC. Note open ports (`nmap -sV`), what it phones home to (router/Pi-hole logs).
3. **Pick a tier** from the matrix:
   - **T0 network block**: DNS/firewall-level kill of ads and telemetry. Zero brick risk. Works on everything.
   - **T1 soft debloat**: disable/uninstall user-0 packages, settings hardening. Reversible.
   - **T2 root/jailbreak**: persistent control on stock firmware.
   - **T3 custom firmware**: replace the OS (OpenWrt, Tasmota, ESPHome, OpenBeken, LineageOS).
4. **Back up before T2/T3.** Dump stock firmware to `dumps/<id>/` and record its SHA-256 in the device note.
5. **Analyze with REA** (below), act, log the result in the device note.

## REA tooling that applies here

Firmware images (vendor downloads or flash dumps), needs Binwalk 3.1.x / Unblob 26.6.x; see [docs/firmware-analysis.md](../docs/firmware-analysis.md):

```sh
rea inspect-firmware-regions homelab/dumps/<id>/stock.bin
rea extract-firmware homelab/dumps/<id>/stock.bin homelab/dumps/<id>/extracted
```

Pull an ELF out of the extraction and hand it to Ghidra-backed analysis (MIPS profile exists for router-class SoCs).

Android TV / Google TV / Fire TV / Android head units over ADB; see [docs/adb-device-analysis.md](../docs/adb-device-analysis.md):

```sh
rea list-adb-devices
rea inspect-adb-device <serial>
rea list-adb-packages <serial>                 # full package inventory -> device note
rea pull-adb-package <serial> <pkg> --output-directory <outdir>  # keep a copy first
rea inspect-android-package <outdir>/<pkg>/base.apk
rea uninstall-adb-package <serial> <pkg>       # pm uninstall --user 0 (reversible, see playbook)
```

REA does not do `pm disable-user` or `cmd package install-existing`; use raw `adb shell` for those (see `playbooks/android-tv-debloat.md`).
