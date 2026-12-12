# Stock firmware 5.2.0: exact diff vs 5.1.9 (Adventurer 5M & 5M Pro)

Current public and OTA-advertised release for both **Adventurer 5M** and
**Adventurer 5M Pro**. Linked from the official
[5M download page](https://www.flashforge.com/blogs/download-document/adventurer-5m)
and
[5M Pro download page](https://www.flashforge.com/blogs/download-document/adventurer-5m-pro)
as `Firmware_5.2.0-2.2.3`.

**Result: 5.2.0 changes only `software/config/server.json`,
`software/firmwareExe`, and `software/md5sum.list` on both models.** Kernel
(`2.1.6`), MCU (`2.2.3`), library (`2.5.0`), installer (`flashforge_init.sh`),
splash images, and all other software files are byte-identical to 5.1.9.

## Provenance

| field | 5M Pro 5.1.9 | 5M Pro 5.2.0 | 5M 5.1.9 | 5M 5.2.0 |
|---|---|---|---|---|
| artifact | `Adventurer5MPro-5.1.9-2.2.3-20260911.tgz` | `Adventurer5MPro-5.2.0-2.2.3-20261110.tgz` | `Adventurer5M-5.1.9-2.2.3-20260828.tgz` | `Adventurer5M-5.2.0-2.2.3-20261110.tgz` |
| date | 2026-09-11 | 2026-11-10 | 2026-08-28 | 2026-11-10 |
| size | 68 515 840 B | 68 679 680 B | 68 495 360 B | 68 669 440 B |
| sha256 | `f024772c23032377…890a` | `9ed6db5985800736…0778` | `55257c0def0ce14d…2554` | `0e801fb0f257caab…f708` |
| source | official OSS `AD5MP固件/` | official OSS `AD5MP固件/`, linked on Pro page | official OSS `AD5M固件/` | official OSS `AD5M固件/`, linked on 5M page |

Live OTA (`update.voxelshare.com`, `app_id=35`, probed 2026-12-12):
- `platform=28` (5M) and `platform=29` (5M Pro) on `5.1.9` are both offered
  **`v5.2.0`**.
- Both platforms on `5.2.0` return `code: 1306` (`Latest release version not
  found`).

Official OTA changelist shipped with `v5.2.0`:

1. Added support for server region switching.
2. Added folder operations on the USB interface.
3. Fixed occasional time-lapse video and image capture anomalies.
4. Fixed issues with Wi-Fi connection and saved network records.
5. Fixed display issues in the startup wizard and account interface.
6. Fixed other known issues.

## Exact file inventory vs 5.1.9

Prefix-stripped comparison of extracted trees:
- **5M Pro (59 files):** 56 identical, **3 changed**, 0 added, 0 removed.
- **5M (60 files, includes `freecach.sh`):** 57 identical, **3 changed**, 0
  added, 0 removed.

| path | 5.1.9 | 5.2.0 |
|---|---|---|
| `software/config/server.json` (both) | 201 B · sha256 `813045ab8248a14e…efc7` | **383 B (+182 B)** · sha256 `1f634df84c239fbe…9265` |
| `software/firmwareExe` (5M Pro) | 9 785 589 B · sha256 `9f26c092bad36514…a52d` · BuildID `0e1fc8f3…bfbb` | 9 946 238 B · sha256 `7cb00b58d2691094…c100` · BuildID `2c17b131…34a5` · **+160 649 B** |
| `software/firmwareExe` (5M) | 9 766 609 B · sha256 `31eee6a033acaeb1…aa4c` · BuildID `a594dccf…dc4f` | 9 941 432 B · sha256 `0a3543529ff38e0b…1f3b` · BuildID `41c24f77…d435` · **+174 823 B** |
| `software/md5sum.list` (5M Pro) | 1357 B · `015f2d8b458c302d…24a5` | 1357 B · `567ae2d22f3ed566…ce82` (`server.json` + `firmwareExe` MD5s updated) |
| `software/md5sum.list` (5M) | 1357 B · `7a9e2deb5f45767f…6894` | 1357 B · `c02125a37400957a…314e` (`server.json` + `firmwareExe` MD5s updated) |

Kernel (`uImage` 5 195 072 B, `sunxi.dtb`, `8821cu.ko`), MCU
(`Mainboard-20230831.bin`, `Eboard-20231012.hex`, `mcu.img`), library
(`nim.tar`, `ffstartup-arm`), `flashforge_init.sh`, `run.sh`, `auto_run.sh`,
`ntpclient`, `mencoder`, `play`, splash images, and `client/*` are
byte-identical to 5.1.9.

## Updated config: `software/config/server.json`

Identical on both 5M and 5M Pro:

```json
{
    "platform": {
        "bootstrapUrl": "https://center.voxelshare.com",
        "appUrl": "",
        "healthxUrl": "https://api.fdmcloud.flashforge.com/healthx/liveness",
        "sliceWeb": "",
        "web": "",
        "version": "",
        "report": "",
        "lastDomainSyncMs": 0
    },
    "update": {
        "testEnv": false,
        "manualEnvLock": false
    }
}
```

Compared to 5.1.9, `platform.appUrl` is cleared (now resolved dynamically at
runtime) and replaced by `bootstrapUrl: "https://center.voxelshare.com"`, plus
regional domain slots (`sliceWeb`, `web`, `version`, `report`), a sync
timestamp (`lastDomainSyncMs`), and an `update.manualEnvLock` flag.

## `firmwareExe` behavior delta (strings)

- **Server region switching (`GlobalDomainManager` / `GlobalDomainManager.cpp`):**
  - Spawns a background pthread that queries
    `https://center.voxelshare.com/global/v1/domains/query` (passing `model=`,
    `fw_version=`, and device SN) and writes resolved endpoints (`apiDomain`,
    `sliceWeb`, `web`, `version`, `report`, `lastDomainSyncMs`) to
    `server.json`.
  - Supports remote region switching over MQTT via `pull_global_domain_cmd`
    (`doRegionSwitchReconnect`, `sigDomainChanged` → `slotDomainChanged`).
  - If the bootstrap query returns empty `domains` data (`onEmptyDomainsData`),
    the printer treats the device as unbound and clears cached account info
    (`device not bound (empty domains data), cached account info cleared`,
    `slotAccountCleared`).
  - Setting `manualEnvLock: true` in `server.json` suppresses automatic domain
    overwrites (`manual env lock, skip apply domains, keep appUrl=`).
- **New outbound hosts (3 added on both models):**
  - `https://center.voxelshare.com` (production region bootstrap).
  - `https://api.flash3dcloud.com:32443` (new test/staging API endpoint).
  - `https://update.flash3dcloud.com:32445` (`/api/updates/check`,
    `/api/updates/v2/download_url` — new HTTPS test/staging OTA endpoint).
- **Removed outbound hosts / security cleanup:**
  - Plaintext-HTTP dev OTA `http://10.33.11.172:32112/api/updates/check` and
    `…/v2/download_url` are **removed** (replaced by HTTPS
    `update.flash3dcloud.com:32445`).
  - Legacy `https://hz.sz3dp.com:11002` is **removed**.
  - Legacy `https://update.sz3dp.com:10443` and
    `https://update.cn.sz3dp.com:10443` remain in both binaries.
- **Geo / timezone lookup:** `https://ipinfo.io/timezone` is now present in
  **5M 5.2.0** as well (Pro already had it in 5.1.9), alongside
  `https://ipinfo.io/country`. Both 5M 5.2.0 and Pro 5.2.0 now have identical
  URL/host sets.
- **MQTT fallback:** Adds HTTP command polling fallback when MQTT disconnects
  (`mqtt connect lost, start http cmd fallback, lastMsgId=`, `setMqttOnline`).
- **Timelapse & camera fixes:** Encodes to `/timelapse_tmp.mp4` before
  `mv -f` (`create video failed, delete broken mp4:`, `delay video generating,
  skip tmp:`, `remove delay video tmp residue:`). Still invokes
  `/opt/ffmpeg-4.0.2/bin/ffmpeg` (binary still absent from the OTA tarball;
  `mencoder` still shipped). Adds detached camera thread guard
  (`camera thread exited, skip join(detached)`).
- **USB folder operations:** Adds UI and filesystem helpers for recursive
  directory deletion (`Delete folder and all files in it ?`, `removeDir:`,
  `mkdir fail:`).

## Cross-model (5M Pro 5.2.0 vs 5M 5.2.0)

Same frozen kernel/MCU/library and identical `server.json` + URL/host set.
Only the long-standing model-specific files differ:
- 5M includes `freecach.sh`; Pro does not.
- `flashforge_init.sh` (Pro 6266 B vs 5M 6436 B), `software/auto_run.sh`,
  `software/run.sh`, and `software/firmwareExe` (Pro 9 946 238 B vs 5M
  9 941 432 B).

## ReForge impact

- **cloudblock (`S00cloudblock`) gaps:** Add the **3 new 5.2.0 hosts** —
  `center.voxelshare.com`, `api.flash3dcloud.com`, and
  `update.flash3dcloud.com` — alongside `ipinfo.io` (introduced in 5.1.9).
  `pool.ntp.org` remains unblocked on purpose.
- **Kernel / MCU / library:** Still frozen (`kernel-2.1.6`, `control-2.2.3`,
  `library-2.5.0`). Byte-identical kernel build and MCU update path hold for
  5.2.0.
- **USB `.tgz` install:** `flashforge_init.sh` unchanged on both models.
  Forge-X also reports stock 5.2.0 compatibility.

## Reproduce

```sh
A=blobs/stock
./fetch-all-firmware.sh    # Pro 5.2.0 and 5M 5.2.0 are in firmware-manifest.tsv
mkdir -p /tmp/p519 /tmp/p520
tar -xf "$A/Adventurer5MPro-5.1.9.tgz" -C /tmp/p519
tar -xf "$A/Adventurer5MPro-5.2.0.tgz" -C /tmp/p520
tar -xf /tmp/p519/software-5.1.9.tar.xz -C /tmp/p519
tar -xf /tmp/p520/software-5.2.0.tar.xz -C /tmp/p520
diff -u /tmp/p519/config/server.json /tmp/p520/config/server.json
cmp /tmp/p519/firmwareExe /tmp/p520/firmwareExe   # differs
```
