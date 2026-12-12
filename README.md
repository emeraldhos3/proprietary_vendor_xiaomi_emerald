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

The inherited lists currently describe OS3.0.305.0.WNFMIXM. The migration to
OS3.0.308.0.WNFMIXM is not complete. Extraction generates vendor build descriptions
and local binary output; this repository alone is not a ready-to-build vendor tree.

The ignore rules keep the usual extracted binaries out of routine commits. They
are not a license grant or a substitute for reviewing files before publishing.
Each donor component retains its original ownership and applicable terms.
