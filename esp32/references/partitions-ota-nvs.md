# Partitions, OTA, NVS

Partition table default 0x8000, app 0x10000; nvs/otadata/phy_init/app slots; factory vs ota_0/ota_1; otadata selects slot; rollback only if app marks valid. OTA writes inactive app slot only, never bootloader/partition table. Layout/framework change via OTA leaves old layout; use serial or double-OTA.

NVS is wear-levelled key-value, holds credentials/preferences, plaintext unless NVS encryption enabled, erased values may linger. Filesystem subtype must match; uploadfs separate. Dual-slot: isolated build dirs, hash/size per slot, verify booted image by behavior. Signed OTA differs from hardware secure boot.
