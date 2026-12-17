# Pins, strapping, boot

Boot pin: GPIO0 classic/S2/S3, GPIO9 C2/C3/C6/H2, GPIO28 C5. Second strap: classic GPIO2 low, S2/S3 GPIO46 low, C-family GPIO8 high, C5 GPIO27 high for download mode. Classic GPIO12 high selects 1.8V flash and can brick boot on 3.3V modules; GPIO15 low silences ROM log. Internal pulls about 45k ohm are easily overridden.

Flash/PSRAM pins are never GPIO: classic GPIO6-11 (16/17 PSRAM WROVER), S3 GPIO26-32 (+33-37 octal PSRAM), C3 GPIO12-17; verify exact chip table. Classic GPIO34-39 input-only, no pulls. ADC2 unusable while Wi-Fi runs on classic; prefer ADC1. Touch/JTAG/Ethernet are pin-bound; I2C/UART/PWM/RMT route via GPIO matrix.

Decode ROM boot log rst/boot values before guessing. Auto-reset DTR/RTS circuits and native USB Serial/JTAG boards fail differently; state transport before flash instructions.
