# Router to OpenWrt (T3)

1. Exact model + hardware revision from the sticker. Look it up in the [OpenWrt Table of Hardware](https://openwrt.org/toh/start). Revision matters: v1 supported does not mean v2 is.
2. Read the device page fully: install method (web UI factory image, TFTP, UART), known bricks, flash layout.
3. Back up stock: vendor firmware download to `homelab/dumps/<id>/stock.bin`, plus a flash dump if reachable. Record SHA-256.
4. Recon the stock image with REA:
   ```sh
   rea inspect-firmware-regions homelab/dumps/<id>/stock.bin
   rea extract-firmware homelab/dumps/<id>/stock.bin homelab/dumps/<id>/extracted
   ```
5. Get the image from [firmware-selector.openwrt.org](https://firmware-selector.openwrt.org/); verify sha256sum.
6. Flash via the documented method, wired connection, no power interruptions.
7. Post-install: set root password, `adblock` or `adguardhome` package, disable WPS, DoH/DoT upstream, VLAN off IoT junk.

Recovery: most supported devices have a TFTP recovery or a UART header; know which before flashing.
