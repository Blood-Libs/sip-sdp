# Third-Party Notices and Specification References

`sip_sdp` (`github:Blood-Libs/sip-sdp`) is an independent, clean-room implementation written in pure Blood `v0.0.26` (`caps: []`, zero `unsafe`, zero OS/network/clock I/O, zero external dependencies, compatible with native LLVM targets, the Blood BIR VM, and freestanding `wasm32-unknown-unknown`).

## Open Specifications Implemented

### 1. IETF RFC 3261 — SIP: Session Initiation Protocol (and Extensions)
- **Primary Reference:** J. Rosenberg et al., *SIP: Session Initiation Protocol*, IETF RFC 3261, June 2002 (<https://datatracker.ietf.org/doc/html/rfc3261>)
- **Extension RFCs Covered:**
  - **RFC 3262** — Reliability of Provisional Responses in SIP (`PRACK`)
  - **RFC 3515** — The SIP Refer Method (`REFER`, compact `r` -> `Refer-To`)
  - **RFC 3428** — SIP Extension for Instant Messaging (`MESSAGE`)
  - **RFC 6665** — SIP-Specific Event Notification (`SUBSCRIBE`, `NOTIFY`, compact `o` -> `Event`, `u` -> `Allow-Events`)
  - **RFC 3311** — The SIP `UPDATE` Method
  - **RFC 2976 / RFC 6086** — The SIP `INFO` Method
  - **RFC 3903** — SIP Extension for Event State Publication (`PUBLISH`)
  - **RFC 3581** — Symmetric Response Routing (`rport` parameter in `Via`)
  - **RFC 2617 & RFC 7616** — HTTP/SIP Digest Access Authentication (`MD5`, `MD5-sess`, `SHA-256`, `SHA-256-sess`, `qop=auth|auth-int`)
- **Scope:** RFC 3261 §19.1 `sip:`/`sips:` URIs (IPv4, bracketed IPv6 `[::1]`, parameters, headers), §20 `name-addr`/`addr-spec`, §7.3.1 LWS header unfolding, §7.3.3 compact header expansion, §7.5 CRLF keepalive handling, §18.3 TCP stream framing via `Content-Length`, typed `Via`/`CSeq`/`From`/`To`/`Contact` (incl. `*`)/`Route`/`Record-Route`/Digest Auth headers, and §8.2.6.2 response construction.

### 2. IETF RFC 8866 — SDP: Session Description Protocol
- **Reference:** A. Begen, P. Kyzivat, C. Perkins & M. Handley, *SDP: Session Description Protocol*, IETF RFC 8866 (obsoletes RFC 4566), January 2021 (<https://datatracker.ietf.org/doc/html/rfc8866>)
- **Scope:** Session-level (`v=0`, `o=`, `s=`, `i=`, `u=`, `e=`, `p=`, `c=` incl. multicast `/ttl/num`, `b=`, `t=`, `r=`, `z=`, `k=`, `a=`) and media-level (`m=` incl. `/port-count`, `i=`, `c=`, `b=`, `k=`, `a=`) parsing & canonical `\r\n` serialization, plus `a=rtpmap`, `a=fmtp`, `a=rtcp-mux`, and direction (`sendrecv`/`sendonly`/`recvonly`/`inactive`) inheritance.

### 3. WebRTC SDP Extension Specifications
- **IETF RFC 8445** — *Interactive Connectivity Establishment (ICE)* (<https://datatracker.ietf.org/doc/html/rfc8445>): typed `a=candidate` parser & formatter (`foundation`, `component-id`, `transport`, `priority`, `address`, `port`, `typ host|srflx|prflx|relay`, `raddr`, `rport`, `tcptype`, `generation`, `ufrag`, and arbitrary extensions).
- **IETF RFC 8122** — *Connection-Oriented Media Transport over TLS in SDP* (<https://datatracker.ietf.org/doc/html/rfc8122>): typed `a=fingerprint` DTLS certificate hash parser and hex-pair validation.
- **IETF RFC 8843 / RFC 5888** — *Negotiating Media Multiplexing Using SDP (BUNDLE)* (<https://datatracker.ietf.org/doc/html/rfc8843>): typed `a=group:BUNDLE` and `a=mid` helpers.
- **IETF RFC 5576** — *Source-Specific Media Attributes in SDP* (<https://datatracker.ietf.org/doc/html/rfc5576>): typed `a=ssrc` parser.
- **IETF RFC 4145** — *TCP-Based Media Transport in SDP* (<https://datatracker.ietf.org/doc/html/rfc4145>): typed `a=setup` (`active`, `passive`, `actpass`, `holdconn`).

### 4. IETF RFC 8259 — JSON Data Interchange Format
- **Reference:** T. Bray, *The JavaScript Object Notation (JSON) Data Interchange Format*, IETF RFC 8259, December 2017 (<https://datatracker.ietf.org/doc/html/rfc8259>)
- **Scope:** Structured `sip_to_json` and `sdp_to_json` serialization built on Blood `std.json.Writer`.

## License

This implementation is licensed under the MIT License (see `LICENSE`). All specification copyrights remain with the IETF Trust and their respective authors.
