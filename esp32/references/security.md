# Security

Secure Boot, Flash Encryption, NVS Encryption are different. NVS plaintext even with flash encryption unless NVS encryption enabled. eFuse burns irreversible; development vs release mode, key revocation, secure download, JTAG disable permanent, explicit approval and sacrificial board first.

Home fleet default: API encryption, OTA password, signed OTA where available, no eFuse burning, unless threat model stated. Credentials in dumps, provisioning, TLS memory cost, anti-rollback counters considered.
