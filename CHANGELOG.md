# Changelog

All notable changes to `sip_sdp` are documented in this file.

## [0.1.0] - 2026-12-30

### Added
- **SIP URI, Name-Addr & Zero-Alloc Framing (`error.blood`, `sip_uri.blood`):**
  - Full RFC 3261 §19.1 `SipUri` (`sip:`/`sips:`, userinfo with optional password, IPv4, bracketed IPv6 `[::1]`, port, `;params` including `transport`/`lr`/`maddr`/`ttl`/`user=phone`, `?headers`) and §20 `NameAddr` (quoted/escaped display names, unquoted token display names, angle-bracketed URIs, and bare `addr-spec` parameter disambiguation).
  - 256-byte O(1) LUT RFC 3261 §25.1 token validator (`is_valid_sip_token`, `is_valid_sip_token_bytes`), zero-allocation `peek_sip_start_line`, and zero-allocation TCP stream framer `next_sip_frame` (CRLF keepalive skipping, `\r\n\r\n` + `Content-Length`/`l` scanning with folded-line and conflict detection), all verified under `@budget(max_heap_allocs: 0)`.
- **RFC 3261 SIP Messages, Compact Expansion & Typed Headers (`sip_headers.blood`, `sip.blood`):**
  - Complete `SipMethod` enum (`INVITE`, `ACK`, `BYE`, `CANCEL`, `REGISTER`, `OPTIONS`, `PRACK`, `SUBSCRIBE`, `NOTIFY`, `PUBLISH`, `INFO`, `REFER`, `MESSAGE`, `UPDATE`, `Extension(str)`).
  - Full SIP parser (`parse_sip`, `parse_sip_str`) with RFC 3261 §7.3.1 LWS multi-line header unfolding and automatic §7.3.3 compact header expansion (`v`/`f`/`t`/`i`/`m`/`l`/`c`/`e`/`s`/`k`/`o`/`u`/`r`).
  - Typed parsers & formatters for `Via` (multi-hop comma & multi-line, `branch` magic cookie, `rport`, `received`, `ttl`, `maddr`), `CSeq`, `From`, `To`, `Contact` (including wildcard `*`), `Route`, `Record-Route`, and Digest Auth (`Authorization`, `WWW-Authenticate`, `Proxy-Authenticate`, `Proxy-Authorization`).
  - Pure Blood Digest response calculation (`compute_digest_response`, `compute_digest_response_md5_sha256`, `compute_digest_response_with_body`, `DigestParams.compute_response`) supporting RFC 2617 `MD5`/`MD5-sess` and RFC 7616 `SHA-256`/`SHA-256-sess` (`auth`, `auth-int`, and RFC 2069 legacy mode), verified against official RFC 2617 & RFC 7616 test vectors.
  - Automatic RFC 3261 §8.2.6.2 response builder (`build_sip_response`, `build_sip_response_with_sdp`), canonical `\r\n` wire serializer (`format_sip`, `format_sip_str`), and direct SIP->SDP bridge (`SipMessage.parse_sdp_body`).
- **RFC 8866 SDP & WebRTC Extensions (`sdp.blood`):**
  - Full RFC 8866 `SessionDescription` & `MediaDescription` parser and canonical `\r\n` writer (`v=0`, `o=`, `s=`, `i=`, `u=`, `e=`, `p=`, multicast `c=`, `b=`, `t=`/`r=`, `z=`, `k=`, `a=`, `m=` with `/port-count`).
  - Typed WebRTC / RTP attribute parsers & accessors: `RtpMap` (`a=rtpmap`), `Fmtp` (`a=fmtp`), `IceCandidate` (RFC 8445 `a=candidate` host/srflx/prflx/relay/tcp + extensions), `DtlsFingerprint` (RFC 8122 `a=fingerprint`), `SsrcAttribute` (RFC 5576 `a=ssrc`), `BundleGroup` (RFC 8843 `a=group:BUNDLE` + `a=mid`), `SetupRole` (RFC 4145 `a=setup`), `MediaDirection` inheritance (`sendrecv`/`sendonly`/`recvonly`/`inactive`), and `a=rtcp-mux`.
- **RFC 8259 JSON Exporters (`json.blood`):**
  - `sip_to_json` (including structured `uri`, headers, embedded parsed `sdp` for `application/sdp`, and `body_hex` fallback for non-UTF-8 payloads) and `sdp_to_json` powered by `std.json.Writer`.
- **Verification Suite:**
  - 20 Blood test suites covering RFC 3261 literal messages, WebRTC Chrome/Firefox-style SDP offers, RFC 2617 & RFC 7616 Digest test vectors, `@budget(max_heap_allocs: 0)` proofs, and 5 `std.Tape` property & arbitrary-byte fuzz suites.
