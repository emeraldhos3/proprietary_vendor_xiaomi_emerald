# Xiaomi emerald proprietary integration

This public repository is reserved for vendor integration metadata. Proprietary
binaries and partition images are not published here.

The extraction lists and launch scripts live in
[emeraldhos3/device_xiaomi_emerald](https://github.com/emeraldhos3/device_xiaomi_emerald/tree/vendor-v2):

- `proprietary-files.txt`: selected system-side and vendor files;
- `proprietary-firmware.txt`: firmware inputs;
- `extract-files.sh`: entry point for official LineageOS extract-utils;
- `setup-makefiles.sh`: regenerate build descriptions from local extracted files;
- `EXTRACTION.md`: dependencies, usage and donor status.

Map this repository to `vendor/xiaomi/emerald` in an Android checkout. Map the
official [LineageOS extract-utils](https://github.com/LineageOS/android_tools_extract-utils)
project to `tools/extract-utils` (the current integration uses `lineage-24.0`).

From the checkout root, provide your own locally prepared donor dump:

```bash
./device/xiaomi/emerald/extract-files.sh /absolute/path/to/dump
```

The device list now selects OS3.0.308.0.WNFMIXM. This public repository remains
metadata-only. Authorized project builders can use the separate private
`emeraldhos3/vendor_xiaomi_emerald` repository, branch `hyperos-3.0.308`, at the
same checkout path instead of extracting on each build server. Do not assign both
repositories to that path at once. A working ROM still requires platform integration
and device validation; this public repository alone is not a binary vendor tree.

The ignore rules keep the usual extracted binaries out of routine commits. They
are not a license grant or a substitute for reviewing files before publishing.
Each donor component retains its original ownership and applicable terms.
