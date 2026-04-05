# TWRP Build Control Protocol (v3)

**The Zero-Doubt Engineering Standard for TWRP Development.**

This repository contains the authoritative 1,262-line protocol designed to eliminate the "trial and error" approach to TWRP development. By shifting from software assumptions to binary verification and hardware reality, this protocol ensures a functional, decrypting, and hardware-interfaced build on the first flash.

## Key Innovations

*   **ABI/Binder Bitness Parity (Rule 32):** Mathematically prevents the fatal IPC crash by tying `TARGET_USES_64_BIT_BINDER` to the Keymaster HAL bitness rather than the kernel.
*   **Transitive Dependency Audit (Section 6B):** A recursive `readelf -d` procedure that identifies 100% of the proprietary library tree required for FBE decryption.
*   **Init Hook Parity (Section 7B):** A forensic diffing procedure that ensures proprietary storage controllers, power regulators, and touch digitizers receive the exact `sysfs` calls needed to wake up.
*   **The Bootloader Gate (Section 1.8):** Explicit mapping of AVB 2.0 signatures and Rollback Indexes to prevent hard-rejection by the device's Root of Trust.

## How to Use

1.  **Clone the Protocol:** Copy `OUTLINE.md` into your device tree folder.
2.  **Fill the Slots:** Use automated extraction tools (like `unpackbootimg` and `readelf`) to fill every verified hardware value.
3.  **Pass the Rules:** Satisfy all 32 Validation Rules in Section 9.
4.  **Audit the Output:** Perform the Section 11 binary audit before flashing.

## Authorship & Contribution

This protocol was built from the TWRP source outward. It is device-agnostic and designed for any Android architecture in existence. Contributions to improve the logic for upcoming Android versions (14/15+) are welcome via Pull Requests.

---
*Built for engineers who demand absolute certainty.*
