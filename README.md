# QR Transfer

File transfer by light: a single self-contained HTML page. One screen blinks QR codes,
the other device's camera reads them — no network, no server. Built to be hosted on
Ethereum Swarm.

- **Send**: text or a file is wrapped in a small container (magic, filename, MIME type,
  size, and a CRC-32 over all of it). Frames carry the container's raw bytes as Base45
  text (RFC 9285) in a QR alphanumeric segment, after a short byte-mode header: 8.25
  bits per byte, where base64 in byte mode costs 10.67. A container of up to 2,254 bytes
  goes out as a single `QRD|<base45 container>` code (EC level M). Bigger ones stream as
  **fountain-coded** frames (`QRD|<transferId>|<k>|<len>|<seed>|<base45 xor-block>`, EC
  level L, fixed QR version per transfer), the container cut into `k` chunks of the
  frame size: first a systematic pass (each of the `k` chunks once, in order — a clean
  first pass completes immediately), then an endless deterministic stream of repair
  frames, each the XOR of a pseudo-random half of all chunks (seed in the
  frame). Any repair frame can patch whatever the receiver is missing, so a missed frame
  never costs another full loop. Frames are generated live — no pre-render stall on
  large payloads.
- **Receive**: live camera scanning — one decode per new camera frame (as fast as decode
  completes, up to the camera's frame rate; a ~40 Hz timer in browsers without
  `requestVideoFrameCallback`) with the native `BarcodeDetector` API where available
  (Android Chrome) and jsQR everywhere else; jsQR reads only the centre square of the
  camera image, outlined with a dashed guide on the preview — or dropped/uploaded QR
  images, fed through a GF(2)
  elimination decoder: a receiver missing m chunks needs about m + 2 repair frames,
  whichever ones it catches. Output is the received container as base64 (the Encoded data box), plus a
  decode panel (image preview / text / download). Before showing anything, the receiver
  checks the container's CRC-32; a mismatch is reported as corrupt and the transfer starts
  over. Downloads keep the sender's filename (path characters replaced); only a nameless
  payload falls back to `qr-transfer-<id>.<ext>`.
- **Compression**: before wrapping, a body of 768 B or more is gzip-compressed with the
  browser's built-in `CompressionStream` (computed locally, no network) and sent that way
  only if it saves more than 64 B: a big win on text, CSV, JSON or SVG, none on photos,
  video or archives. Bit 0 of the container's flags byte marks a gzip body, and the CRC-32
  covers the compressed bytes as sent. The receiver decompresses after the CRC-32 check;
  gzip's own CRC-32 then checks the result, and output over 64 MB is refused.

## Usage

Open `index.html` — from disk, `python3 -m http.server`, or a Swarm gateway. The camera
requires a secure context: HTTPS gateways and `localhost` work, and `file://` works in
most desktop browsers; plain `http://<lan-ip>` does not (use the image-upload path
there). Receiving a compressed transfer needs the Compression Streams API (Chrome 80,
Firefox 113, Safari 16.4 or newer); an older receiver says so instead of showing the file,
and an older sender just sends uncompressed.

Practical pacing at the defaults (500 B chunks, 8 fps): a 50 KB incompressible file (a
photo, say) is ~103 chunks ≈ 13 s for the systematic pass, then repair frames for whatever
was missed. Frames shown ≈ one pass ÷ the fraction the camera catches, plus about 2: one
pass + ~6 % at 5 % frame loss, + ~25 % at 20 %, + ~68 % at 40 %, regardless of *which*
frames were dropped. The page warns above 100 KB to send (the file, gzip-compressed if
that helps, plus its container header), and again above 500 KB. Transfers are hard-capped
at 9,999 chunks — the frame format's limit (≈ 4.77 MB of file at the default 500 B frame
size). Frame formats are hard cutovers. Earlier codes are no longer read: sequential `QRX` frames,
`QRF` and `QRG` fountain frames, `QRC` fountain frames and single codes (base64 bodies),
including previously exported frame PNGs, and pre-container single codes (bare base64
or data URI). The camera skips them silently;
uploading one says it comes from an older version (an old typed-text code, being plain
base64, gets "not a transfer from this tool"). Older copies of this page likewise
ignore the new `QRD` codes. Sender and receiver must both run this version.

Self-test (full in-memory optical round trip, no camera needed):

```
index.html?selftest
```

Sender-side **Export frames** downloads frame PNGs (20 per click) that can be dropped
straight into the Receive tab — a camera-free end-to-end check.

## FAQ

**Does my data leave the device?** No. The CSP meta tag (`default-src 'none'`) blocks
every network request, and nothing is written to disk. Reload the page and it's all
gone.

**How much can I send?** One QR code holds a container of up to 2,254 bytes (about 2.2 KB
of file, minus its name and type). Past that, files stream in up to 9,999 chunks:
roughly 1.9, 4.77 or 7.6 MB at 200, 500 or 800-byte frames. Anything over 100 KB to send
(after any compression) gets a warning. Small transfers stay pleasant; multi-hundred-KB
ones mean minutes of holding the phone still. Text, CSV, JSON and other compressible files
are gzip-compressed first and often shrink several-fold (20 KB of repetitive text can fit
one code); photos, video and archives are already compressed and go as they are.

**Can a normal scanner app read the codes?** No. Every code, even a single one, is a
`QRD|` frame carrying a Base45 container. Use this app to read them.

**What if the receiver misses frames?** Nothing to do. Repair frames keep coming and
any one of them can fill any gap, so a dropped frame costs seconds, not another lap
through the whole sequence.

**Is the transfer verified?** Yes, against accidental damage. The file travels in a
container with a CRC-32 over its name, type, size and bytes as sent (a compressed body is
checked again by gzip's own CRC-32 after decompression). The receiver checks it
before offering the result, and a mismatch restarts the transfer. CRC-32 catches
misreads, not deliberate tampering: it is not a cryptographic hash.

**Are filenames kept?** Yes. The filename and MIME type travel inside the checksummed
container, and Download uses the original name. Typed text has no name.

**What about EXIF/GPS data in photos?** The file's bytes are sent exactly as-is, so any
EXIF, XMP, or GPS metadata embedded in a JPEG/PNG/WebP travels through untouched — the
app doesn't strip it. Picking such a file on the Send tab shows a warning (stronger if
it specifically finds a GPS tag) so you can strip it yourself first if that matters.

**The camera won't start?** It needs permission and a secure page (HTTPS or localhost).
If it stays dead, drop QR images into the Receive tab instead; screenshots decode
better than photos anyway.

On a hosted copy, also check the server's `Permissions-Policy` header:
`curl -sI <url> | grep -i permissions-policy`. It must allow the camera (`camera=(self)`
or no `camera` entry), not `camera=()`. The gateway sets this header, not the page: the
gwei.domains gateway sent `camera=()` until
[lucadonnoh/gwei-names#57](https://github.com/lucadonnoh/gwei-names/pull/57).

## Deploy to Ethereum Swarm

```bash
mkdir -p dist && cp index.html og.png dist/
swarm-cli upload dist --stamp <batch-id>
```

Needs a Bee node with a funded postage batch — or upload without a node via
[Beeport](https://beeport.ethswarm.org/). Uploading a folder makes Bee build a manifest
and auto-detect `index.html` as the index document, so `/` and `/og.png` both resolve
from one reference. `og.png` is served to crawlers (Facebook/X/Slack/Discord link
previews) from that same manifest — it's never fetched by the page itself, so the zero
external-request guarantee for the running app (enforced by its CSP meta tag) is
unaffected.

## Vendored libraries

Both libraries are inlined **verbatim** into `index.html` so the inline blocks can be
diffed against the npm tarballs to audit the pinned artifact.

| Library | File in tarball | Size | sha256 |
|---|---|---|---|
| `qrcode-generator@2.0.4` (MIT, Kazuhiko Arase) | `package/dist/qrcode.js` | 56,694 B | `79ec86f82856005b1c887905cfccfcfbec3821ca61c7fd5a952faa5f778f791c` |
| `jsqr@1.4.0` (MIT, Cosmo Wolfe) | `package/dist/jsQR.js` | 256,885 B | `bc40c8a15196236b2314db0856f72ca0b49980cd5413b8c852a7349f5fee0859` |

Re-vendoring:

```bash
curl -sL https://registry.npmjs.org/qrcode-generator/-/qrcode-generator-2.0.4.tgz | tar xzf - -O package/dist/qrcode.js > qrcode.js
curl -sL https://registry.npmjs.org/jsqr/-/jsqr-1.4.0.tgz                        | tar xzf - -O package/dist/jsQR.js   > jsQR.js
sha256sum qrcode.js jsQR.js          # must match the table above
grep -c '</script\|<!--' qrcode.js jsQR.js   # must print 0 for both — required for safe inlining
```

Replace the marked `VENDORED` script blocks in `index.html` with the new contents and
update the banners, table, and hashes.

## Disclaimer

Use at your own risk, with no warranty of any kind. A CRC-32 guards each finished transfer
against accidental corruption, not tampering, so keep the original until you've checked
anything that matters. Nothing is stored, either. A reload or
reset throws away all progress and received data.
