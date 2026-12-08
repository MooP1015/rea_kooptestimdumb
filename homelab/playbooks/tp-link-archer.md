# TP-Link Archer (Wi-Fi 7 flagships) and OpenWrt

**Verdict (2026-12): no usable OpenWrt for current Archer Wi-Fi 7 flagships.
Don't flash. Harden stock and do blocking elsewhere.**

| Model        | SoC                               | OpenWrt status                                                                                                                 | Source                                                                                        |
| ------------ | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------ | --------------------------------------------------------------------------------------------- |
| Archer BE800 | Qualcomm IPQ9574 + QCN9274 radios | Unofficial dev build only. Wired works, **Wi-Fi broken** (ath12k firmware load fails). Not in snapshots; target is source-only | [forum thread, Jul 2026](https://forum.openwrt.org/t/openwrt-for-tp-link-be800/227055?page=3) |
| Archer BE550 | Qualcomm (Immersive Home 326)     | WIP PR, Wi-Fi 7 unsupported                                                                                                    | [port request, Jun 2026](https://forum.openwrt.org/t/port-request-for-be550/251308)           |
| Archer BE900 | not confirmed                     | No working build; people bricking NAND                                                                                         | [forum thread](https://forum.openwrt.org/t/support-for-tp-link-be900/152645?page=4)           |
| Archer BE805 | not confirmed                     | Support request only                                                                                                           | [forum thread](https://forum.openwrt.org/t/adding-support-for-tp-link-archer-be805/163049)    |

Older Wi-Fi 6/6E Archers: some are supported, model + hardware version
specific. Check the [Table of Hardware](https://openwrt.org/toh/start) once the
exact model is known.

## Identify yours

Sticker on the bottom: `Archer BExxx` and `Ver: x.x`. Or the Tether app /
`http://tplinkwifi.net` > Advanced > System > Firmware Update shows model and
firmware. Add it to `../inventory.yaml`.

## Do this instead (stock firmware)

1. Update to latest stock firmware, then: disable remote/cloud management if not used, UPnP off, WPS off.
2. Create the IoT/guest network and put TVs + plugs on it.
3. DNS blocking: run AdGuard Home on a Pi or mini PC, set it as DHCP DNS on the Archer. See [network-blocking.md](network-blocking.md). Stock TP-Link firmware can't redirect hardcoded DNS, which limits T0 against Roku/Google devices.
4. Want full control now? Put OpenWrt (or OPNsense) on a cheap supported box as the router and run the Archer in **Access Point mode**. You keep its Wi-Fi 7 radios and get real firewall/DNS control.
5. Re-check OpenWrt status every few months; the qualcommbe target is moving.
