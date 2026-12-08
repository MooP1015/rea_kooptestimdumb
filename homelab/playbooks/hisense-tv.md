# Hisense TV debloat

Hisense ships four different operating systems. Figure out which one first;
the plan is completely different for each.

## Step 0: identify it (2 minutes, at the TV)

1. **Model:** sticker on the back panel, e.g. `65U8N`, `55U65QEVS`. Or Settings > System > About / Device info. Take a photo of the sticker.
2. **OS:** look at the home screen.
   - Google logo, "For you" tab, Google Assistant mic: **Google TV** (older: **Android TV**).
   - Big "Roku" logo, purple grid of app tiles: **Roku TV**.
   - "fire tv" logo, Alexa: **Fire TV Edition**.
   - None of those, Hisense's own UI, "VIDAA" in Settings > About: **VIDAA**.
3. **Firmware version:** same About screen. Write it down.
4. **Kill auto-update now** (Settings > System/Support > System Update > Auto update off). Updates close holes and re-install bloat.
5. Add it to `../inventory.yaml` and copy `../devices/_TEMPLATE.md` to `../devices/<id>.md`.

## Ceiling by OS

| OS                     | Best realistic outcome                                           | Root / custom firmware                                                                     |
| ---------------------- | ---------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Google TV / Android TV | Full ADB debloat, launcher swap, ACR off, DNS block              | No public root for current Hisense MediaTek SoCs (XDA has open threads, no working method) |
| Fire TV Edition        | ADB debloat; Amazon blocks launcher replacement on newer Fire OS | No                                                                                         |
| Roku TV                | Settings + DNS block only                                        | No                                                                                         |
| VIDAA                  | Settings (critical: ACR) + DNS block                             | No. Only a 2021 file-read research bug, no root                                            |

## Google TV / Android TV (the good case)

1. Settings > System > About > tap **Build** 7 times. Developer options > **USB debugging** on (network debugging if offered).
2. Note the TV's IP (Settings > Network). From a laptop on the same network:
   ```sh
   adb connect <tv-ip>:5555        # accept the prompt on the TV, tick "always allow"
   rea list-adb-devices
   rea inspect-adb-device <serial>
   rea list-adb-packages <serial> > ../devices/<id>-packages.txt
   ```
3. Send the package list to Claude. It gets sorted into keep / disable / remove with reasons before anything is touched. Hisense package names differ by model and year, so there is no copy-paste list here on purpose.
4. Run the generic procedure in [android-tv-debloat.md](android-tv-debloat.md): pull a copy, remove one batch, reboot, test HDMI-CEC + casting + the apps you use.
5. Settings to flip regardless:
   - Google TV: Settings > Accounts & Profiles > your account > **Apps only mode** (kills the recommendations/ads row; turns off Google TV recommendations entirely).
   - Settings > Privacy > Ads > **Delete advertising ID** / opt out of personalization.
   - Settings > Privacy (or System > Advanced) > look for **ACR / Viewing information / Smart viewing / Enhanced viewing** and turn it off. The label varies by model; record what yours says in the device note.
6. Optional: install Projectivy Launcher (or similar) from Play, set as default, then disable the stock launcher's ads package.

## Fire TV Edition

1. Settings > My Fire TV > About > click the device name 7 times > Developer options > ADB debugging on.
2. Same ADB flow as above (`rea list-adb-packages`, review, remove in batches).
3. Settings > Preferences > Privacy Settings: **Device Usage Data**, **Collect App Usage Data**, **Interest-based Ads** all off.
4. Don't expect a third-party launcher to stick on current Fire OS.

## Roku TV

1. Settings > Privacy > Advertising > **Limit ad tracking** on.
2. Settings > Privacy > Smart TV experience > **Use info from TV inputs** off (this is Roku's ACR).
3. Rest is network-level: [network-blocking.md](network-blocking.md). Roku tries hardcoded DNS, so the firewall redirect step matters.

## VIDAA

Highest priority here is ACR. A Dec 2026 teardown of a VIDAA set found an
audio-fingerprinting service uploading every ~2.7 s to an ad-tech company,
and the "Personalized Ads" toggle alone did **not** stop it.

1. Settings > Support > Disclaimer and Privacy (Data Sharing / Privacy and EULA) > **withdraw the Enhanced Viewing Service agreement**. On the tested unit, uploads stopped within a second.
2. Settings > System > Advanced Settings > Enhanced Viewing Settings > **Automatic Content Recognition** off, if present.
3. Personalized Ads off too (necessary, not sufficient).
4. DNS block + put it on the IoT VLAN. Ideally verify with router/AdGuard logs that the ACR traffic actually stopped.

Menu paths are from one model (UK 55U65QEVS, VIDAA U9.6); yours may differ.

## Sources

- VIDAA ACR finding: [GadgetReview, 2026-12-01](https://www.gadgetreview.com/?p=434414), researcher repo `github.com/gwerneckp/vidaa-tv-spyware`
- VIDAA 2021 research (no root): [bananamafia.dev](https://bananamafia.dev/post/hisensehax/)
- Hisense MediaTek root, unsolved: [XDA U8G thread](https://forum.xda-developers.com/t/q-hisense-u8g-root-mt5895.4465983/)
