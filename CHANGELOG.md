# Changelog

All notable changes to rtsp-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.3 — 2026-12-02

### Changed

- `rtspauth.hex8` and the `nc` reader of `rtspauth.parse_credentials` use `ascii.hex_digit` and `ascii.hex_value` in place of a digit string and an if chain, and the byte class of `rtspstr.is_token` is `ascii.is_alnum`: 12 lines removed, 3 added.  No signature or answer changed.
- The toolchain floor is 0.26.10.

## 0.1.2

### Changed

- The private `hex_value` of `rtspstr` is `ascii.hex_value`, 10 lines.  No signature or answer of the package changed.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.1

### Changed

- The README program calls `rtsp_receive` without a binding where it needs no events; the `!` after the call still passes a failure to the caller.  No signature of the package changed.
- The manifest declares `host_only = true`: the package is at the host layer and its values are strings, lists and boxed structures, so it allocates and makes no claim for the embedded tier, so a project at the embedded tier does not hold it.  No signature of the package changed.

## 0.1.0

The first release.

### Added

- **`rtspmsg`**, the RTSP message of RFC 7826 (2.0) and RFC 2326 (1.0) read and
  written as bytes: header names in the spelling of the RFCs, folding, the
  Session header with its timeout, the method lists of both versions, the reason
  phrases, stream framing and `validate`.
- **`rtspfield`**, the Transport header in both syntaxes (`client_port` and
  `dest_addr`), Range with NPT times, and RTP-Info in both forms.
- **`rtspframe`**, the connection as messages and `$` interleaved frames, in any
  pieces, and the frame encoder.
- **`rtspauth`**, digest authentication (RFC 7616, RFC 8760: MD5, SHA-256,
  SHA-512-256, the `-sess` forms, qop `auth`) and Basic (RFC 7617).
- **`rtspclient`**, a client session as a step over bytes the caller moves: options,
  describe, setup of the media of the description, play with a range, pause,
  teardown and a keep-alive at half the session timeout, with the challenge
  answered once, the server's own requests answered and interleaved frames delivered.
- The examples of RFC 7826 appendix A and of RFC 2326 section 14 as tests, and a
  client run against appendix A.1.

### Known

- NOT IMPLEMENTED: the server side, pipelining, RECORD and the recording state,
  the `auth-int` qop, the secure transports of RFC 7826, and HTTP tunnelling.
- RFC 2326 section 14.3 is not among the test messages: its example is cut across
  a page of the RFC.
