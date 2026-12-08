# a16x (Galaxy A16 5G, SM-S166V) — bring-up resources

Hi — I own a Galaxy A16 5G (SM-S166V, device a16x, s5e8535 platform) and
noticed there's no a16x device tree yet. I've published a verified parts
census for the unit, drawn from the device itself, as bring-up raw
material for anyone who takes the a16x seat on:

- **Bring-up pack** — parts census, full 13-bus I2C map, and the Device
  Care replacement mapping:
  https://github.com/Qasparr/s5e8535/blob/main/A16X-BRINGUP-PACK.md
- **Device evidence note** — the full readout record behind the pack,
  with the raw Device Info HW+ export:
  https://github.com/Qasparr/s5e8535/blob/experimental/exynos/firmware/firmware/reports/A16-DEVICE-EVIDENCE.md

Headlines: FocalTech touch over I2C (3-0038) — not the a14x SPI parts;
LSM6DSOTR / TCS3701 / MXG4300S / BMP580 sensors behind the SHUB hub;
PN547 at 1-0028 (vs 2B in the a14x tree); SM5714 + SM5461 power;
AW882xx smart-PA; Mali-G68 confirmed.

Open seats, printed as open in the pack: camera CIS identities, panel
vendor, Mali core count, fingerprint vendor (ec618, app-reported),
audio codec on this unit, and 24 unidentified I2C addresses.

Caveat: the unit is the Verizon variant — bootloader locked, and other
variants may differ in parts. This note offers documentation and facts
only. Happy to pull further readouts from the unit on request if they'd
help a bring-up.
