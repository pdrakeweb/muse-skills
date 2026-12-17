# Chip family matrix

Verify against current Espressif datasheets before publishing numbers for a specific board.

| Chip | CPU | SRAM | Wi-Fi | Bluetooth | 802.15.4 | USB | Pick when |
|---|---|---|---|---|---|---|---|
| ESP32 classic | 2x Xtensa LX6 240MHz | 520KB | 4 2.4GHz | Classic+LE4.2 | No | UART bridge | BT Classic, Ethernet MAC |
| ESP32-S2 | 1x LX7 240MHz | 320KB | 4 | None | No | OTG FS | Wi-Fi+native USB, no BLE |
| ESP32-S3 | 2x LX7 240MHz | 512KB | 4 | LE5 | No | OTG FS+Serial/JTAG | Display, camera, PSRAM |
| ESP32-C2 | RISC-V 120MHz | 272KB | 4 | LE5.3 | No | None | Lowest cost |
| ESP32-C3 | RISC-V 160MHz | 400KB | 4 | LE5 | No | Serial/JTAG | General node |
| ESP32-C5 | RISC-V+LP 240MHz | 384KB+16KB LP | 6 dual-band | LE | Yes | Serial/JTAG | Only dual-band Wi-Fi |
| ESP32-C6 | RISC-V+LP 160MHz | 512KB+16KB LP | 6 2.4GHz | LE5.3 | Yes | Serial/JTAG | Matter/Thread/Zigbee |
| ESP32-H2 | RISC-V 96MHz | 320KB | None | LE5.3 | Yes | Serial/JTAG | Thread/Zigbee end device |
| ESP32-P4 | 2x RISC-V+LP 400MHz | 768KB | None | None | No | OTG HS+FS | MIPI, companion radio |

Radio decides first, then PSRAM, GPIO, price. Only classic has BT Classic. H2/P4 have no Wi-Fi; P4 has no radio. Module suffixes encode flash/PSRAM (N16R8 class); WROVER implies PSRAM, U.FL variants external antenna. ESP8266: no BLE, ADC/deep-sleep wake quirks, GPIO16-RST.
