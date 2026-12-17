# Debugging

First evidence: ROM boot log, reset reason, panic/backtrace, heap, firmware version/hash. Keep exact elf per flashed image; addr2line/IDF monitor decode. Abort vs exception vs watchdog vs brownout differ. Coredump flash/UART, GDBStub serial, JTAG/OpenOCD built-in USB Serial/JTAG on S3/C3/C6/H2/P4 vs external classic; JTAG pins conflict.

esptool chip-id/flash-id/read-flash before destructive ops; erase-flash removes NVS/credentials; baud fallback. Native USB CDC port disappears on reset/deep sleep. Watchdogs task/interrupt/RTC; ESPHome reboot_timeout defaults stay unless measured reason.
