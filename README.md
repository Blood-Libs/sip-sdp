# `sip_sdp`

<!-- blood-libs:header:start -->
<p align="left"><a href="https://github.com/Blood-Libs/sip-sdp/actions/workflows/ci.yml"><img src="https://github.com/Blood-Libs/sip-sdp/actions/workflows/ci.yml/badge.svg" alt="CI"></a> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/blood-v0026.svg" alt="Blood v0.0.26"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/caps-empty.svg" alt="caps: []"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/unsafe-zero.svg" alt="0 unsafe"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/wasm-freestanding.svg" alt="wasm32 0 imports"> <img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/license-mit.svg" alt="MIT"> <a href="https://nerdofertas.com/"><img src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/badges/sponsor-nerd-ofertas.svg" alt="sponsor: Nerd Ofertas"></a></p>

> **Install (`Blood v0.0.26`):** `blood pkg add github:Blood-Libs/sip-sdp@v0.1.0 --name sip_sdp`
> **Docs & Benchmarks:** [blood-libs.github.io/sip-sdp/](https://blood-libs.github.io/sip-sdp/) · **Catalog:** [Blood-Libs Catalog](https://github.com/Blood-Libs/.github/blob/main/CATALOG.md) · **All 340 benchmarks:** [Blood-Libs/benchmarks](https://github.com/Blood-Libs/benchmarks) · **Category:** Web, HTTP & Wire Protocols

| Target | Blood `v0.0.26` | Rust `1.101` | Delta |
|---|---:|---:|---|
| Native x86_64 | 0.230 ms | 0.506 ms | **Blood 2.20× faster** |
| WASM32 `Oz` gz | 18.8 KiB | 30.3 KiB | -38% |
| Native ELF / RSS | 194.6 KiB / 1656 KiB | 380.1 KiB / 1976 KiB | -49% ELF |
| LLVM Tests | 20/20 passed (0.82s) | N/A | `0 failed` |
<!-- blood-libs:header:end -->

Pure Blood (`v0.0.26`) **sans-I/O** parser, typed header toolkit, TCP stream framer, response builder, and JSON exporter for **SIP (IETF RFC 3261)** and **SDP (IETF RFC 8866)** with full **WebRTC SDP extensions** (ICE, DTLS, BUNDLE, SSRC, RTP/FMTP, setup).

- **Pure & Sans-I/O:** `caps: []`, `0 unsafe`, `0 extern service`, zero OS/socket/clock/filesystem I/O — operates strictly on `[u8]` and `str` in memory.
- **Zero External Dependencies:** depends only on Blood `std` (`std.bytes`, `std.text`, `std.crypto`, `std.json`, `std.enc`).
- **Portable:** compiles and passes across native LLVM, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`.
- **Zero-Allocation Hot Paths Proven:** `is_valid_sip_token`, `is_valid_sip_token_bytes`, `peek_sip_start_line`, and `next_sip_frame` are statically verified under `@budget(max_heap_allocs: 0)`.

## Installation

Add `sip_sdp` in your `package.blood` dependencies:

```blood
Package {
    name: "my_app"
    version: "0.1.0"
    deps: [
        Dep { name: "sip_sdp", git: "https://github.com/Blood-Libs/sip-sdp", tag: "v0.1.0" }
    ]
}
```

## Quick Examples

### 1. Parse SIP INVITE, inspect typed headers, parse SDP body, and build a `200 OK`

```blood
let raw: str = "INVITE sip:bob@biloxi.com SIP/2.0\r\n"
    // ... Via, From, To, Call-ID, CSeq, Content-Type: application/sdp, Content-Length, SDP body
let req: sip_sdp.SipMessage = sip_sdp.parse_sip_str(raw)?
let vias: Vec<sip_sdp.Via> = req.via_headers()?
let from_hdr: Option<sip_sdp.NameAddr> = req.from_header()?
let offer: sip_sdp.SessionDescription = req.parse_sdp_body()?

let resp: sip_sdp.SipMessage = sip_sdp.build_sip_response_with_sdp(
    req,
    200u16,
    "OK",
    .Some("bob-tag-42"),
    offer,
)?
let wire: Vec<u8> = sip_sdp.format_sip(resp)
```

### 2. Zero-Allocation TCP Stream Framing (`@budget(max_heap_allocs: 0)`)

```blood
match sip_sdp.next_sip_frame(tcp_buf) {
    .Complete { frame_start, frame_end, .. } => {
        let msg: sip_sdp.SipMessage = sip_sdp.parse_sip(tcp_buf[frame_start..frame_end])?
        // process msg, advance tcp_buf by frame_end
    },
    .Incomplete { needed } => {
        // wait for more bytes from socket (`needed` tells exact missing body bytes)
    },
    .Invalid { error } => {
        // reject malformed frame
    },
}
```

### 3. Parse a WebRTC SDP Offer (BUNDLE, Opus, ICE, DTLS, SSRC) & Export JSON

```blood
let sdp: sip_sdp.SessionDescription = sip_sdp.parse_sdp(offer_text)?
let bundle_mids: Option<Vec<str>> = sdp.bundle_mids()?
let audio: sip_sdp.MediaDescription = sdp.media[0u64].clone()
let codecs: Vec<sip_sdp.RtpMap> = audio.rtpmaps()?
let fmtps: Vec<sip_sdp.Fmtp> = audio.fmtps()?
let cands: Vec<sip_sdp.IceCandidate> = audio.ice_candidates()?
let dtls: Option<sip_sdp.DtlsFingerprint> = audio.fingerprint()?
let ssrcs: Vec<sip_sdp.SsrcAttribute> = audio.ssrcs()?
let dir: sip_sdp.MediaDirection = sip_sdp.media_direction(sdp, audio)

let json: str = sip_sdp.sdp_to_json(sdp)
```

### 4. SIP Digest Authentication (RFC 2617 MD5 & RFC 7616 SHA-256)

```blood
let digest: str = sip_sdp.compute_digest_response_md5_sha256(sip_sdp.DigestInput {
    algorithm: .Sha256,
    username: "Mufasa",
    realm: "http-auth@example.org",
    password: "Circle of Life",
    method: "GET",
    uri: "/dir/index.html",
    nonce: "7ypf/xlj9XXwfDPEoM4URrv/xwf94BcCAzFZH4GiTo0v",
    nc: .Some("00000001"),
    cnonce: .Some("f2/wE4q74E6zIJEtWaHKaf5wv/H5QzzpXusqGemxURZJ"),
    qop: .Some("auth"),
})?
```

## Module Layout

| File | Responsibility |
|---|---|
| `error.blood` | `SipSdpError` enum & formatter, RFC 3261 §25.1 token 256-byte LUT (`is_valid_sip_token`), zero-alloc ASCII helpers |
| `sip_uri.blood` | `SipScheme`, `SipUri` (IPv4/IPv6 `[::1]`, params, headers), `NameAddr` (RFC 3261 §20), zero-alloc `peek_sip_start_line` & `next_sip_frame` |
| `sip_headers.blood` | `SipMethod`, `SipVersion`, `SipHeader`, compact header expansion (§7.3.3), `Via`, `CSeq`, `Contact` (incl. `*`), `Route`/`Record-Route`, `DigestParams` & MD5/SHA-256 Digest response calculation |
| `sip.blood` | `SipMessage` parser (LWS unfolding, compact expansion, strict `Content-Length`), typed accessors, `build_sip_response`, `build_sip_response_with_sdp`, `SipMessage.parse_sdp_body`, `format_sip` |
| `sdp.blood` | RFC 8866 `SessionDescription` / `MediaDescription` parser & canonical writer, WebRTC typed attribute parsers (`RtpMap`, `Fmtp`, `IceCandidate`, `DtlsFingerprint`, `SsrcAttribute`, `BundleGroup`, `SetupRole`, `MediaDirection`) |
| `json.blood` | RFC 8259 `sip_to_json` (with embedded parsed `sdp` and binary `body_hex` fallback) and `sdp_to_json` over `std.json.Writer` |

## Specification Coverage

| Area | RFC(s) | Status |
|---|---|---|
| SIP URI (`sip:`/`sips:`, IPv4, IPv6 `[::1]`, userinfo, params, headers) | RFC 3261 §19.1 | Complete |
| `NameAddr` / bare `addr-spec` parameter disambiguation | RFC 3261 §20 | Complete |
| SIP methods (`INVITE`..`UPDATE` + `Extension`) | RFC 3261, 2976, 3262, 3311, 3428, 3515, 3903, 6665 | Complete |
| LWS header unfolding & all 13 compact header expansions | RFC 3261 §7.3.1, §7.3.3 | Complete |
| Zero-alloc token check, start-line peek & TCP framing (`Content-Length` + keepalives) | RFC 3261 §7.5, §18.3, §25.1 | Complete (`@budget(max_heap_allocs: 0)`) |
| Typed `Via` (multi-hop, `rport`, `received`, `branch` magic cookie), `CSeq`, `Contact` (`*`), `Route`/`Record-Route` | RFC 3261 §20, RFC 3581 | Complete |
| Digest Auth parser/formatter + MD5 / MD5-sess / SHA-256 / SHA-256-sess (`auth` & `auth-int`) | RFC 3261 §22, RFC 2617, RFC 7616 | Complete (verified against RFC test vectors) |
| Automatic SIP response builder (`100`..`699`, `To` tag, `Record-Route`, `Content-Length`) | RFC 3261 §8.2.6.2, §12.1.1 | Complete |
| SDP core (`v=`, `o=`, `s=`, `i=`, `u=`, `e=`, `p=`, `c=`, `b=`, `t=`, `r=`, `z=`, `k=`, `a=`, `m=`) | RFC 8866 (obsoletes RFC 4566) | Complete |
| WebRTC SDP (`rtpmap`, `fmtp`, `candidate`, `fingerprint`, `ssrc`, `group:BUNDLE`, `mid`, `setup`, `rtcp-mux`, direction) | RFC 8445, 8122, 8843, 5576, 4145, 8866 | Complete |
| RFC 8259 JSON serialization (`sip_to_json`, `sdp_to_json`) | RFC 8259 | Complete |

## Limitations & Non-Goals (v0.1.0)

- **Sans-I/O Scope:** No UDP/TCP/TLS/WebSocket network transport, DNS SRV/NAPTR lookup, or SIP transaction/dialog state-machine timers (e.g. Timer A–K). Those belong in a host-side layer built on top of `sip_sdp`.
- **URI Schemes:** Request-URIs and `NameAddr` URIs currently parse `sip:` and `sips:` schemes (`tel:` RFC 3966 and `urn:` service URIs are not yet modeled).
- **SDP Offer/Answer Engine:** `sip_sdp` parses, validates, queries, and serializes SDP and WebRTC attributes; full RFC 3264 offer/answer codec intersection is out of scope for v0.1.0.
- **Cryptography Note:** Digest authentication uses Blood's `std.crypto.md5` and `std.crypto.sha256` (pre-alpha, unaudited); MD5 is included solely for legacy SIP PBX interoperability.

## Verification

```sh
blood check
blood test --engine vm
blood lint
```

The test suite comprises 20 Blood test suites (including 5 `std.Tape` property/fuzz suites and `@budget(max_heap_allocs: 0)` proofs on token validation, start-line peeking, and TCP stream framing).

<!-- blood-libs:benchmarks:start -->
## Benchmarks (Blood `v0.0.26` / pkg `v0.1.0` vs Rust `1.101`)

Measured on Linux x86_64 (AMD Ryzen 9 9950X3D, Ubuntu 24.04 Docker, Clang 18.1.3, LLD/`wasm-ld` 18.1.3, `rustc 1.101.0`, Node.js v22.24.0 V8, `wasm-opt` 108, `gzip -9 -n`) against `sdp-types` 0.3.2 using identical fixtures, identical FNV-1a 64-bit output checksums (`2996645478432202175`), ABBA interleaving, and `5×` liveness gates. Full harness and all 340 libraries: [`Blood-Libs/benchmarks`](https://github.com/Blood-Libs/benchmarks).

**Workload:** 98-sip-sdp Benchmark Workload (RFC 8866 WebRTC SDP Session & Typed Media Attribute Parsing)

| Metric | Blood `v0.0.26` (`0 unsafe`) | Rust `1.101` (`lto=fat`) | Comparison |
|---|---:|---:|---|
| **Native x86_64 speed** (median, 15 ABBA) | 0.230 ms/call | 0.506 ms/call | **Blood 2.20× faster** |
| **Native Peak RSS** (`/usr/bin/time -v`) | 1656 KiB | 1976 KiB | -16% |
| **Native ELF binary** (stripped release) | 194.6 KiB | 380.1 KiB | -49% |
| **Release build time** (cold) | 1.6s | 7.7s | 4.8× faster Blood build |
| **WASM32 speed** (Node V8, 0 host imports) | 0.442 ms/call | 0.715 ms/call | **Blood 1.62× faster** |
| **WASM32 `speed` size** (raw / `gzip -9 -n`) | 76.8 KiB / **24.0 KiB** | 104.3 KiB / 36.7 KiB | -35% gzip |
| **WASM32 `size + wasm-opt -Oz`** (raw / gz) | 48.0 KiB / **18.8 KiB** | 70.3 KiB / 30.3 KiB | -38% gzip |
| **Native LLVM test suite** (`--engine native`) | `ok listed=0 picked=20 executed=20 passed=20 failed=0 skipped=0 refused=0` (0.82s) | — | 0 failed, 0 refused |

> **Honest note:** **Blood is 2.20× faster natively** (`0.230 ms` vs `0.506 ms`) and **Blood is 1.62× faster in WASM32** (-38% `Oz` gz), with `0 unsafe`, `caps: []`, -49% native ELF, and -16% Peak RSS.
<!-- blood-libs:benchmarks:end -->

<!-- blood-libs:sponsor:start -->
## Sponsor

<p align="center">
  <a href="https://nerdofertas.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-dark.svg">
      <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg">
      <img alt="Maintained and sponsored by Nerd Ofertas (nerdofertas.com)" src="https://raw.githubusercontent.com/Blood-Libs/.github/main/assets/sponsor-strip-light.svg" width="100%">
    </picture>
  </a>
</p>

Maintained and sponsored by [Nerd Ofertas](https://nerdofertas.com/).
<!-- blood-libs:sponsor:end -->

## License

MIT — see [`LICENSE`](LICENSE) and [`NOTICE.md`](NOTICE.md).
