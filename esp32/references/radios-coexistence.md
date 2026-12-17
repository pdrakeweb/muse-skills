# Radios and coexistence

One shared 2.4GHz RF path per chip, time-division arbitrated; 802.15.4 normal RX is lowest priority and goes deaf during Wi-Fi/BLE. Wi-Fi station + BLE scan/advertise/connect stable; softAP+BLE unstable; Wi-Fi + Thread/Zigbee end device stable; Wi-Fi + Thread/Zigbee router unstable/unsupported. Border router/gateway wants two SoCs with separate antennas.

BLE proxy scanning, active connections, Wi-Fi backhaul share radio and heap; Ethernet backhaul frees both. Connection slots cost heap. Wi-Fi 2.4GHz only except C5. ESP-NOW, BLE Mesh, Matter, Zigbee roles each carry coexistence caveat. Classic BT only classic ESP32.
