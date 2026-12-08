# Whole-house network blocking (T0)

Zero brick risk, covers every device including ones that can't be rooted.

1. Run AdGuard Home or Pi-hole on a Pi / mini PC / OpenWrt router. Hand it out as the only DNS via DHCP.
2. Block hardcoded DNS: firewall-redirect outbound 53/udp+tcp to the resolver; block known DoH endpoints and 853/tcp from IoT clients.
3. Put IoT on its own VLAN/SSID with no access to the LAN, WAN allowed only where needed.
4. Let it run a week. Export per-client query logs into each device note ("Cloud endpoints it calls"). That is the recon data for deciding what else to block or what the device really needs.
5. Add TV-specific blocklists (ACR/telemetry for LG, Samsung, Roku, Amazon); test that streaming apps still play.

Caveat: some devices fall back to hardcoded IPs or refuse to work without their cloud. Note those in the device file.
