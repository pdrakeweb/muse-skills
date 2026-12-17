# ESPHome

Prefer variant over board; board sets pin aliases, variant selects chip. State flash size when non-default. ESP-IDF default and required for C5/C6/H2/P4 and full BLE proxy; Arduino only when component forces it, with partition/OTA consequence stated.

Audit packages: list components, entities, log level, fallback AP, SNTP, web server, debug, intervals before including. Pin external components to tag/commit. Heap-heavy: web_server, captive portal/fallback AP, debug, DEBUG logging, logger buffer, API max_connections, BLE proxy slots, LVGL, voice, mdns, diagnostic intervals under 60s. Production lean, debug overlay separate.

Record ESPHome and framework versions every build; defaults change between releases. Secrets via !secret. Fallback AP is recovery decision with heap cost. Lambdas bounded, no allocation churn. on_boot priorities and deep_sleep interplay with API/OTA windows stated.
