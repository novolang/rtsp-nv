# rtsp-nv

RTSP, the Real Time Streaming Protocol
([RFC 7826](https://www.rfc-editor.org/rfc/rfc7826), version 2.0, and
[RFC 2326](https://www.rfc-editor.org/rfc/rfc2326), version 1.0), is the text
protocol that IP cameras, media servers and set-top boxes use to control a stream:
a client asks for the description of a presentation, sets up the transport of each
medium, plays a range, pauses and tears down, and the media itself travels as RTP,
either on its own UDP ports or on the same TCP connection as the commands. This
package brings the protocol to novo-lang as messages and a client session that a
caller drives with bytes it moves itself and a clock it reads itself.

## What it is

A program that pulls a stream from a camera needs five things: to read and write
the messages of both versions, to read the structured headers (Transport, Range,
Session, RTP-Info), to cut the connection into messages and interleaved binary
frames, to answer a Basic or Digest challenge, and to run the session: describe,
set up, play, keep alive, tear down. This package is those five. The RTP itself,
and the sockets it arrives on, are the caller's.

It has no socket, no clock and no source of randomness. A program that uses it gives
`rtsp_receive` the octets that arrive on the connection, sends the octets of each
`EV_SEND` event, calls `rtsp_tick` when `rtsp_next_deadline` says to, and passes a
seed from which the client-nonce of a digest is made.

**Both versions share the grammar,** so one reader serves both and a message says
which it is (`major`, `minor`). What differs is above it: the transport syntax
(`client_port` in 1.0, `dest_addr` in 2.0), the methods (ANNOUNCE and RECORD in
1.0, PLAY_NOTIFY in 2.0), the feature negotiation, and some status codes. The
client writes the form of the version it was made for and reads both.

**The description is read with sdp-nv,** and a description it refuses is scanned
for its media and their `a=control` attributes all the same: the first example of
RFC 7826 appendix A puts `a=` lines before `t=`, as cameras do.

## Install

```
novo pkg add rtsp-nv
```

## Example

A client describes a presentation, sets up its one audio stream on the RTSP
connection itself, and plays from 30 seconds. The server's answers are written out,
and the last carries a frame of RTP after it. Each request is shown on one line.

```novo
use std.bytes
use std.str
use rtspclient
use rtspfield
use rtspmsg

// The request a command sent, one line to a row.
fn shown(evs: [RtspEvent]) -> Str
    str.trim(str.replace_all(bytes.to_str(evs[0].data), "\r\n", " | "))

fn main() [io]
    var c = rtspclient.rtsp_client("rtsp://example.com/twister.3gp", 2, "", "", "seed", "demo/1.0")
    println(shown(rtspclient.rtsp_describe(var c, 0)!))
    // DESCRIBE rtsp://example.com/twister.3gp RTSP/2.0 | CSeq: 1 | User-Agent: demo/1.0 | Accept: application/sdp |  |

    // The server answers with the description of one audio stream.
    let sdp = "v=0\r\no=- 1 1 IN IP4 192.0.2.5\r\ns=-\r\nc=IN IP4 0.0.0.0\r\nt=0 0\r\nm=audio 0 RTP/AVP 0\r\na=control:trackID=1\r\n"
    let described = "RTSP/2.0 200 OK\r\nCSeq: 1\r\nContent-Base: rtsp://example.com/twister.3gp/\r\nContent-Type: application/sdp\r\nContent-Length: " + str.from_int(str.len(sdp)) + "\r\n\r\n" + sdp
    let evs = rtspclient.rtsp_receive(var c, bytes.from_str(described), 20)!
    println("${evs[0].kind == rtspclient.EV_DESCRIBED} ${c.media[0].control}")   // true rtsp://example.com/twister.3gp/trackID=1

    // Set the stream up on the RTSP connection itself, as interleaved channels 0 and 1.
    println(shown(rtspclient.rtsp_setup(var c, 0, rtspfield.tcp_transport(0, 1), 30)!))
    // SETUP rtsp://example.com/twister.3gp/trackID=1 RTSP/2.0 | CSeq: 2 | User-Agent: demo/1.0 | Require: play.basic | Transport: RTP/AVP/TCP;unicast;interleaved=0-1 | Accept-Ranges: npt, smpte, clock |  |
    let setup = "RTSP/2.0 200 OK\r\nCSeq: 2\r\nSession: OccldOFFq23KwjYpAnBbUr;timeout=60\r\nTransport: RTP/AVP/TCP;unicast;interleaved=0-1;ssrc=93CB001E\r\n\r\n"
    let _ = rtspclient.rtsp_receive(var c, bytes.from_str(setup), 40)!
    println("${c.session} ${c.state == rtspclient.STATE_READY} ${c.media[0].transport.ssrc}")   // OccldOFFq23KwjYpAnBbUr true 93CB001E

    // Play from 30 seconds; the server answers, and then sends a frame of RTP on channel 0.
    println(shown(rtspclient.rtsp_play(var c, rtspfield.npt_range(30000, -1), 50)!))
    // PLAY rtsp://example.com/twister.3gp/ RTSP/2.0 | CSeq: 3 | User-Agent: demo/1.0 | Range: npt=30- | Session: OccldOFFq23KwjYpAnBbUr |  |
    let playing = "RTSP/2.0 200 OK\r\nCSeq: 3\r\nSession: OccldOFFq23KwjYpAnBbUr\r\nRange: npt=30-634.10\r\n\r\n"
    let rtp = bytes.from_byte_list([36, 0, 0, 3, 128, 0, 0])
    let got = rtspclient.rtsp_receive(var c, bytes.concat([bytes.from_str(playing), rtp]), 60)!
    println("${got[0].kind == rtspclient.EV_PLAYING} ${got[0].text} ${got[1].kind == rtspclient.EV_FRAME} ${got[1].channel} ${bytes.len(got[1].data)}")   // true npt=30-634.10 true 0 3
    println("${rtspclient.rtsp_next_deadline(c)}")   // 30060
```

Build and test with `novo pkg build` and `novo test tests`.

## What the package contains

| Module | Contents |
| --- | --- |
| `rtspclient` | The client session: `rtsp_client`, the commands `rtsp_options`, `rtsp_describe`, `rtsp_setup`, `rtsp_play`, `rtsp_pause`, `rtsp_teardown` and `rtsp_keepalive`, and `rtsp_receive`, `rtsp_tick` and `rtsp_next_deadline`. It keeps the media of the presentation, the session and its timeout, answers a 401 or 407 once, answers the server's own requests, and delivers interleaved frames. |
| `rtspmsg` | The message of both versions: reading and writing, the header operations, the Session header, the method lists, the reason phrases, stream framing and `validate`. |
| `rtspfield` | Transport (both syntaxes, written for the version asked), Range with NPT times, and RTP-Info. |
| `rtspframe` | The connection as a stream of messages and `$` frames: `framer_feed` and `encode_frame`. |
| `rtspauth` | Digest (RFC 7616, RFC 8760: MD5, SHA-256, SHA-512-256, the `-sess` forms, qop `auth`) and Basic (RFC 7617). |
| `rtspstr`, `rtsperr` | The string helpers of the grammar and the error type. |

Every `pub` declaration is documented where it is declared, and
[the package's page](https://novo-lang.org/packages/rtsp-nv) is that
reference.

## The rules a user needs

1. **The caller moves the bytes.** `rtsp_receive` takes the octets that arrived,
   in any pieces, and answers a list of `RtspEvent`. A message that cannot be read
   is dropped; a stream that is no longer RTSP (a Content-Length that is not a
   number, a buffer over its limit) is an error, and the connection should be closed.
2. **One request at a time.** A command is refused with `RtspWrongState` while the
   answer to the last one is awaited. The answer is matched by CSeq. An answer that
   does not come in `reply_timeout` milliseconds (10,000) is `EV_FAILED` with the
   status 0.
3. **The states are four.** `STATE_INIT` until a SETUP succeeds, `STATE_READY`
   after it and after a PAUSE, `STATE_PLAYING` after a PLAY, `STATE_ENDED` after
   TEARDOWN. PLAY needs a medium set up, PAUSE needs playing, and SETUP is not sent
   while playing.
4. **The URLs come from the description.** The client resolves each `a=control`
   against the Content-Base of the answer, then its Content-Location, then the URL
   that was described. A session-level control other than `*` is the URL that PLAY,
   PAUSE and TEARDOWN go to; otherwise it is the base.
5. **The session is kept alive at half its timeout.** The Session header names the
   timeout in seconds (60 without one, and a later Session header that names none
   leaves it as it was). The keep-alive is GET_PARAMETER when the Public header
   listed it and OPTIONS otherwise; any answer that carries the session counts.
6. **Interleaved media is a frame event.** A transport with `interleaved=0-1` puts
   the RTP of the stream in `$` frames on channel 0 and its RTCP on channel 1;
   `rtsp_receive` answers `EV_FRAME` with the channel and the payload, and
   `encode_frame` builds one to send.
7. **A challenge is answered once for each request.** With a user name and password
   the client answers Basic or Digest as the challenge says, and sends credentials
   with later requests; a digest carries a rising nonce count. A second 401 to the
   same request is a failure, and so is one with a scheme the package does not
   answer.
8. **The server's requests are answered.** PLAY_NOTIFY, REDIRECT, ANNOUNCE, OPTIONS,
   GET_PARAMETER and SET_PARAMETER get a 200 with the request's CSeq and the session;
   another method gets a 501. The event says what the server asked; what to do about
   a REDIRECT is the caller's.
9. **A header name is spelled as the RFC spells it.** `cseq` and `CSEQ` read as
   `CSeq`; `header_list` splits a list header at commas outside quotes.
10. **A line ends in CRLF.** A bare LF does not end one.

## What is not included

- **The server side:** NOT IMPLEMENTED. There is no server session; `rtspmsg`,
  `rtspfield` and `rtspframe` are what one is built from.
- **Pipelining,** `Pipelined-Requests` of RFC 7826 section 12.4: NOT IMPLEMENTED.
- **RECORD and ANNOUNCE as client commands,** and the recording state of RFC 2326:
  NOT IMPLEMENTED. A server's ANNOUNCE is answered.
- **The `auth-int` quality of protection:** NOT IMPLEMENTED; a challenge that
  offers only it is refused. Algorithms other than MD5, SHA-256 and SHA-512-256
  are refused too.
- **SMPTE and clock arithmetic.** A Range is read and written for the three units;
  only NPT times convert to milliseconds.
- **RTP, RTCP and the sockets for them.** An RTP packet is bytes in an event.
- **Capability negotiation** (`Supported`, `Require`, `Proxy-Require` beyond the
  `play.basic` the 2.0 SETUP carries), and the 2.0 secure transports
  (`Accept-Credentials`, `Connection-Credentials`).
- **Tunnelling over HTTP,** TLS, and a transport other than the connection given.
- **A bare LF as a line end,** which RFC 2326 allows a recipient to accept.

## Tests

The suite is five files under `tests/`. What they assert comes from the RFCs rather
than from an implementation.

`tests/rtspexamples_tests.nv` holds every request and response of the examples of
RFC 7826 appendix A (A.1 to A.7: 61 messages) and of RFC 2326 section 14 (14.1, 14.2,
14.4, 14.5 and 14.6: 46 messages), copied from the text of the RFCs with the line
ends restored to CRLF, the RFC's comment lines left out, a blank line that the RFCs'
typesetting put inside a header block closed up, and a Content-Length set to the
length of the body as printed where the RFC's own number differs. Each is read, is
valid (the one answer in 14.5 with no CSeq is the exception, and must not be), and
is written back to a message that reads the same. Section 14.3 of RFC 2326 is not
included: its example is cut across a page of the RFC.

`tests/rtsp7826_tests.nv` runs the client against the first example of appendix A:
DESCRIBE, SETUP of the audio and the video, PLAY from 30 seconds, PAUSE, PLAY again
and TEARDOWN, with the RFC's answers, and compares each request with the RFC's in
method, URL, CSeq, Transport, Range and Session.

`tests/rtspbase_tests.nv` holds the string helpers, the faults of the start line and
the headers, the Session header, framing on a stream, Transport in both syntaxes
with every refusal, Range and NPT times, RTP-Info, and the frames: a stream in one
piece and an octet at a time, a header cut in two, the buffer limit.

`tests/rtspsession_tests.nv` holds the MD5 and SHA-256 responses of RFC 7616 section
3.9.1 byte for byte, the SHA-512-256 response (computed with Python's hashlib, since
the RFC gives none), Basic as RFC 7617 section 2 writes it, and the client beyond
appendix A.1: RTSP 1.0, out-of-state commands, keep-alive, timeouts, failures,
challenges, the server's requests and frames.

`tests/coverage.sh` merges the line coverage of the suites over `src/` and prints
it; it reads 100%, with one line excused (the reason is at the line).

## Licence

Apache-2.0. See `LICENSE`.
