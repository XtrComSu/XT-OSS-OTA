# XT-OSS OTA channel

Metadata-only repository for XT-OSS updates on Samsung Exynos 9611.

- `devices/<device>.json` — read by `com.infinity.updater` on the device
- `changelog/<device>.txt` — shown in the Updater
- ROM zips are release assets on this repository

Endpoint:
`https://raw.githubusercontent.com/XtrComSu/XT-OSS-OTA/main/devices/<device>.json`

Artifacts per release:
- `XT-OSS-<ver>-<device>-ota.zip` — normal update (does not touch recovery)
- `XT-OSS-<ver>-<device>-full_build.zip` — full install, includes recovery.img
