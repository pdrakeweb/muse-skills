# Power, sleep, brownout

Budget TX peaks 250-360mA class; regulator 500mA+, bulk capacitance at module, short wide 3.3V traces. Brownout resets coincide with radio start; check reset reason and rail before firmware. Disabling brownout detector is diagnostic, not fix.

Modem-sleep keeps connection; light-sleep keeps RAM; deep-sleep keeps RTC domain only and reboots on wake. Deep-sleep current is a board number: chip microamps, dev boards often milliamps from LDO/USB/LEDs. Measure board. RTC memory survives deep sleep; normal RAM does not. Hold/isolate pins to stop leakage. Battery math includes reconnect, DHCP, TLS awake time.
