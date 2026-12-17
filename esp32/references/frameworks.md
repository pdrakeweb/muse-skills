# Frameworks

Everything sits on ESP-IDF: Arduino-ESP32 layers over it, ESPHome builds against it by default. ESPHome for HA nodes, Arduino for library prototypes, ESP-IDF for peripheral/power/security control.

PlatformIO ini is contract: pin platform/framework, board, partitions, monitor speed, upload protocol/port. ESP-IDF sdkconfig/menuconfig, component manifest, FreeRTOS priorities/core pinning, Kconfig memory/power options recorded. Arduino setup/loop is FreeRTOS task; String churn, partition scheme, USB CDC/PSRAM settings, library pinning. State ESP-IDF, Arduino, ESPHome, PlatformIO versions together.
