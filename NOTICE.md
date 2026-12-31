# NOTICE

`ntp_wire` (`Blood-Libs/ntp-wire`) is an independent, clean-room pure Blood
implementation of the **RFC 5905 (NTPv3/NTPv4)**, **RFC 7822 (NTP Extension
Fields)**, and **RFC 8915 (Network Time Security — NTS)** binary wire codec,
exact Q32.32/Q16.16 fixed-point & 128-bit offset/delay/distance engine,
zero-allocation Extension Field & stream iterators, and canonical slice and
growable wire writers.

## Upstream Reference Studied

- **Project:** `pendulum-project/ntpd-rs` (renamed to `trifectatechfoundation/statime`),
  crates `ntp-proto 1.9.0` & `statime-ntp 2.0.0`
  - **Repository:** <https://github.com/pendulum-project/ntpd-rs> (redirects to
    <https://github.com/trifectatechfoundation/statime>)
  - **Commit SHA studied:** `540a3ceb98d57b970c2f1bc79c825aa5f507443f`
    (`Release 2.0.0-beta.20261224`) and crates.io release `ntp-proto 1.9.0`
  - **Original Authors / Copyright:** Copyright (c) 2022–2026 Trifecta Tech
    Foundation, Tweede Golf, ISRG Prossimo, David Venhoek, Folkert de Vries,
    Dion Dokter, Ruben Nijveld, and contributors
  - **Original License:** `Apache-2.0 OR MIT`

## Specifications Implemented

- **IETF RFC 5905 (Network Time Protocol Version 4) & RFC 1305 (NTPv3):**
  - Core fixed-point types (§6): 64-bit Q32.32 `NtpTimestamp`, signed Q32.32
    `NtpDuration`, 32-bit Q16.16 `NtpShort`, `log2` poll & precision exponents,
    and Era 0 / Era 1 (`2036-02-07`) rollover-safe wrapping arithmetic
  - 48-byte fixed packet header (§7.3): `LeapIndicator`, `NtpVersion` (`V3`, `V4`),
    `NtpMode` (`0..=7`), `stratum`, `poll`, `precision`, `root_delay`,
    `root_dispersion`, `reference_id` (Stratum 0 Kiss-o'-Death §7.4, Stratum 1
    IANA ASCII primary clocks, Stratum 2..=15 IPv4/MD5(IPv6)), and all four
    64-bit timestamps
  - Clock offset `theta = ((t2 - t1) + (t3 - t4)) / 2`, round-trip delay
    `delta = (t4 - t1) - (t3 - t2)`, exchange dispersion `epsilon`, and root
    synchronization distance `lambda` (§8, §11.1, §A.5.1.1) in exact 128-bit
    fixed-point integer arithmetic
- **IETF RFC 7822 (Network Time Protocol Version 4 Extension Fields):**
  - Strict §7.5 disambiguation between 4-byte-aligned extension fields (minimum
    16 octets when followed by another EF or `>= 12B` MAC; minimum 24 octets
    before a 4-byte crypto-NAK; minimum 28 octets for the final EF without a
    MAC) and trailing Legacy MACs (4B crypto-NAK, 12B legacy DES, 20B MD5 /
    RFC 8573 AES-CMAC, 24B SHA-1)
  - `NO_OPERATION` (`0x0200` / `0x8200` / `0xC200`), `PADDING` (`0xF501`), and
    arbitrary unknown extension fields preserved verbatim
- **IETF RFC 8915 (Network Time Security for NTP):**
  - Extension field framing and typed zero-copy decoding for
    `UNIQUE_IDENTIFIER (0x0104)` (§5.3), `NTS_COOKIE (0x0204)` (§5.4),
    `NTS_COOKIE_PLACEHOLDER (0x0304)` with all-zero body validation (§5.5),
    `NTS_AUTHENTICATOR (0x0404)` with `nonce_len`, `ciphertext_len`, 4-byte
    padded `nonce`, `ciphertext`, and trailing padding (§5.6), inner decrypted
    short extension fields (`>= 4B`, §5.5), and `NTSN` Kiss-o'-Death NAK (§5.2)

This repository contains no code copied verbatim from any upstream Rust crate;
all Blood source files are original implementations written in Blood `v0.0.26`
and licensed under the Apache License, Version 2.0 (see `LICENSE`).
