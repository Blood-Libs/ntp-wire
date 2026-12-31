# Changelog

All notable changes to `ntp_wire` (`Blood-Libs/ntp-wire`) will be documented in this file.

## [0.1.0] - 2026-12-31

### Added
- **Error Taxonomy & Binary Helpers (`error.blood`):**
  - Zero-allocation `@derive(Copy, Eq, Show)` `NtpError` covering truncation,
    buffer sizing, NTP version/leap/mode checks, RFC 7822 extension field
    alignment/length/bounds errors, NTPv3 extension rejection, legacy MAC length
    validation, RFC 8915 `NTS_COOKIE_PLACEHOLDER` non-zero rejection,
    `NTS_AUTHENTICATOR` length validation, timestamp overflow, and writer state
    guards.
  - Checked `u64` arithmetic, 4-byte alignment helpers, zero-alloc slice checks,
    and fast big-endian load/store helpers.
- **NTP Time & Exact Fixed-Point Engine (`time.blood`):**
  - Exact two's-complement `Int128` eliminating intermediate overflow and 1-ULP
    rounding drift in RFC 5905 clock offset, round-trip delay, PPM dispersion
    scaling, and multi-era Unix nanosecond conversions.
  - `NtpTimestamp` (64-bit Q32.32), wrapping `diff`/`wrapping_add`/`wrapping_sub`
    across the 2036 Era 0 → Era 1 rollover, `to_unix_nanos(era)` /
    `from_unix_nanos` (0 ns round-trip error across Era 0 and Era 1),
    `infer_era`, and `truncated_second_bits`.
  - `NtpDuration` (signed Q32.32), `NtpShort` (unsigned Q16.16), `log2` poll &
    precision conversions, and RFC 5905 §8 / §11.1 `compute_offset`,
    `compute_delay`, `compute_packet_root_distance`, and `compute_clock_sample`.
- **48-Byte NTPv3/NTPv4 Header & Kiss-o'-Death (`packet.blood`):**
  - `LeapIndicator`, `NtpVersion` (`V3`, `V4`), `NtpMode` (`0..=7`),
    `ReferenceId` with stratum-aware decoding (`KissCode` for Stratum 0
    including `DENY`/`RSTR`/`RATE`/`INIT`/`STEP`/`NTSN`, `PrimaryRefId` for
    Stratum 1 `GPS`/`ATOM`/`NIST`/`PPS`/etc., IPv4/MD5(IPv6) for Stratum 2..=15,
    unsynchronized for Stratum `>= 16`), and `NtpHeader` parse/write/builders.
- **RFC 7822 Extension Fields, RFC 8915 NTS & Legacy MAC (`ext.blood`):**
  - Strict RFC 7822 §7.5 disambiguation separating 4-byte-aligned extension
    fields from trailing Legacy MACs (`4B` crypto-NAK, `12B` DES, `20B`
    MD5/AES-CMAC, `24B` SHA-1).
  - Zero-alloc `ExtFieldIter` (wire `>= 16B` and decrypted NTS plaintext `>= 4B`),
    `NtsAuthenticatorView` (`nonce_len`, `ciphertext_len`, `nonce`, `ciphertext`,
    4B nonce & trailing padding), `TypedExtFieldView`, `NtpPacketView`,
    `parse_packet`, `NtpPacketIter` (`u16 LE` framing), and `NtpFixedPacketIter`.
- **Canonical Zero-Alloc & Growable Wire Writers (`writer.blood`):**
  - `@derive(Copy)` `SliceNtpWriter` over `mut [u8]` and owned `NtpWriter` over
    `std.bytes.Bytes`, automatically enforcing 4-byte zero padding, RFC 7822
    §7.5.1.4 final-EF 28-octet padding when un-MAC'd, and 24-octet padding
    before a 4-byte crypto-NAK.
- **Verification Suite (`time_packet_tests.blood`, `ext_writer_tests.blood`, `property_tests.blood`):**
  - 31 BIR VM tests (0 failed, 0 refused) including Wireshark & `ntpd-rs` byte
    vectors, adversarial RFC 7822 MAC/EF collision tests, `@budget(max_heap_allocs: 0)`
    proofs, `std.Tape` property tests (64 seeds verified), and zero-trap fuzzing.
