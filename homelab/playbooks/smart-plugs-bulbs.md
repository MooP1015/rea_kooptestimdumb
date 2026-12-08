# Smart plugs, bulbs, switches (T3)

1. Identify the chip. FCC ID photos, or open it. ESP8266/ESP32 vs Beken BK7231N/T vs Realtek RTL87xx vs other.
2. **ESP-based** (Sonoff, many older Tuya, Shelly): Tasmota or ESPHome. Shelly gen2+ can OTA to community firmware; others need serial flash (USB-UART at 3.3V, hold GPIO0 to ground at boot).
3. **Beken / Realtek** (most Tuya-branded since ~2021): [OpenBeken](https://github.com/openshwprojects/OpenBK7231T_App) or LibreTiny-ESPHome.
   - Try OTA first with tuya-cloudcutter if the device's current firmware is on its supported list (don't update the device via the Tuya app first).
   - Otherwise serial flash (bk7231tools / ltchiptool), pads usually labelled TX1/RX1.
   - Back up the stock flash before writing; it holds the device's GPIO config.
4. Point everything at Home Assistant over MQTT or native ESPHome API. Block the devices from WAN at the router.

If the chip is unsupported, fall back to T0: block WAN, control locally via tuya-local.
