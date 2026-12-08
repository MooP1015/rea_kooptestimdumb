# Android TV / Google TV / Fire TV debloat (T1)

Reversible. No root. Removes packages for user 0 only; the APK stays on
`/system`, so a factory reset or `install-existing` brings it back.

1. Settings > Device Preferences > About > tap Build 7x. Developer options > enable USB/network debugging.
2. `adb connect <tv-ip>:5555`, accept the prompt on the TV.
3. Inventory and snapshot:
   ```sh
   rea list-adb-packages <serial> > ../devices/<id>-packages.txt
   adb -s <serial> shell pm list packages -s > ../devices/<id>-system-pkgs.txt
   ```
4. For each candidate: identify it (`rea inspect-adb-package <serial> <pkg>`), optionally keep a copy (`rea pull-adb-package`), log it in the device note's bloat table.
5. Remove or disable:
   ```sh
   rea uninstall-adb-package <serial> <pkg>            # pm uninstall --user 0
   adb -s <serial> shell pm disable-user --user 0 <pkg> # softer; app stays installed but dead
   ```
6. Restore if something breaks:
   ```sh
   adb -s <serial> shell cmd package install-existing <pkg>
   adb -s <serial> shell pm enable <pkg>
   ```

**Never remove:** the launcher before installing a replacement, `com.android.*`
providers, Google Play Services on Google TV (breaks casting/sign-in), the
vendor's input/HDMI-CEC service, or anything named `*setupwizard*` / `*tvsettings*`.
Remove one batch at a time and reboot between batches.

Typical safe targets (verify per device): vendor "recommendations"/ads services,
ACR/viewing-data packages (Samba TV, vendor `*acr*`), preinstalled streaming
apps you don't use, vendor app stores, feedback/analytics agents.
