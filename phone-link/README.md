# AImation Phone Link Golden Bytes

This folder holds the golden test vectors for the AImation phone link. Both AImation (`fixtures/shared/phone-link/`) and AimationCamera (`shared/phone-link/`) pin the same commit of this repository and test their encoders, decoders, and clock math against these exact bytes.

## Rules

- **Versioning**: A change to a byte layout or a required field raises `PROTOCOL`. A new optional field or a new example file does not. Protocol v3 peers reject v2 cleanly with error id `camera.app.protocol`.
- **Exact JSON text contract**: Writers emit compact JSON (no spaces outside strings, no trailing newline). Key order and number spelling are part of the contract: integers have no decimal point (`1`, `320`, never `1.0`), floating-point numbers use shortest standard representation (`0.3`, `1.0`, `0.0`, never `0.30`). Field names are camelCase with a unit suffix (`_ns`, `_s`, `_ms`, `_mb`, `_mm`, `_hz`, `_deg`, `_bytes`).
- **Bytes preserved**: `.gitattributes` sets `* -text` so git never rewrites line endings.
- **QR address and WebSocket endpoints**:
  - QR URL: `https://<pc ipv4>:47613/?key=<link key>&fp=<sha256 of the certificate's DER, 64 lowercase hex>&v=3`
  - Control socket: `wss://<pc ipv4>:47614/control?key=<key>&session=<32-hex-sid>`
  - Media socket: `wss://<pc ipv4>:47614/media?key=<key>&session=<32-hex-sid>`
  - The link key is valid until the camera closes on the PC.

## `PROTOCOL`

One byte: `3` (no newline).

## Frame Header (`.bin`)

96 bytes, little-endian (`struct.pack('<4sBBBBQQqI7f2H6fI', ...)`), followed on the media socket by `payloadBytes` of H.264 Annex B (kinds `0`..`2`) or an `AIMD` depth payload (kind `4`) in the same WebSocket binary message. Each `f32` is the nearest IEEE 754 binary32 to the decimal listed.

| Offset | Type | Field | Notes |
|---|---|---|---|
| 0 | 4 bytes | `magic` | ASCII `AIMF` (`0x41 0x49 0x4D 0x46`) |
| 4 | u8 | `version` | Equals `PROTOCOL` (`3`) |
| 5 | u8 | `stream` | `0` = live main camera, `1` = offline upload |
| 6 | u8 | `kind` | `0` parameter sets (SPS+PPS), `1` key frame, `2` delta frame, `3` end of take, `4` depth frame |
| 7 | u8 | `flags` | bit0 recorded, bit1 exposure locked, bit2 focus locked, bit3 white balance locked, bit4 K valid, bit5 IMU valid, bits 6-7 zero |
| 8 | u64 | `seq` | Counts every media message from 1 |
| 16 | u64 | `frameIndex` | Counts camera frames from 0; a gap is a dropped camera frame; for kind `4` (depth), holds `nearestRgbFrameIndex` |
| 24 | i64 | `captureTime_ns` | Phone steady clock (for kind `4`, depth frame steady clock ns) |
| 32 | u32 | `exposure_ns` | Exposure duration in nanoseconds (`0` for depth) |
| 36 | f32 | `iso` | Sensor ISO (f32 in binary header; control JSON uses integer ISO) |
| 40 | f32 | `lensPosition` | Focus lens position |
| 44 | 4 x f32 | `fx`, `fy`, `cx`, `cy` | Intrinsics in pixels of this frame (for kind `4`, in pixels of the depth grid `width x height`) |
| 60 | f32 | `zoom` | Zoom factor |
| 64 | 2 x u16 | `width`, `height` | Frame dimensions in pixels (for kind `4`, depth grid dimensions, e.g. `320x180`) |
| 68 | 3 x f32 | `gravity` | Unit vector down in phone frame `(x, y, z)` |
| 80 | 3 x f32 | `rotationRate` | Angular velocity in rad/s `(x, y, z)` |
| 92 | u32 | `payloadBytes` | Length of payload following this header (for kind `4`, `16 + compressedOrRawBytes`) |

### `header-delta.bin` (96 bytes)

`version = 3`, `stream = 0`, `kind = 2` (delta), `flags = 0x37`, `seq = 1240`, `frameIndex = 1234`, `captureTime_ns = 8123456789012`, `exposure_ns = 4000000`, `iso = 320.0`, `lensPosition = 0.62`, `fx/fy/cx/cy = 2871.3/2871.3/1921.4/1079.2`, `zoom = 1.0`, `width/height = 3840/2160`, `gravity = (0.01, -0.99, 0.05)`, `rotationRate = (0.001, 0.0, -0.002)`, `payloadBytes = 183211`.

### `header-key.bin` (96 bytes)

`version = 3`, `stream = 0`, `kind = 1` (key), `flags = 0x3F`, `seq = 1206`, `frameIndex = 1200`, `captureTime_ns = 8122890122345`, `exposure_ns = 4000000`, `iso = 320.0`, `lensPosition = 0.62`, `fx/fy/cx/cy = 2871.3/2871.3/1921.4/1079.2`, `zoom = 1.0`, `width/height = 3840/2160`, `gravity = (0.01, -0.99, 0.05)`, `rotationRate = (0.0, 0.0, 0.0)`, `payloadBytes = 912345`.

### `header-end.bin` (96 bytes)

`version = 3`, `stream = 0`, `kind = 3` (end of take), `flags = 0x01`, `seq = 2461`, `frameIndex = 2400`, `captureTime_ns = 8143456789012`, remaining numeric fields zero, `payloadBytes = 0`.

### `header-upload.bin` (96 bytes)

`version = 3`, `stream = 1` (offline upload), `kind = 1` (key), `flags = 0x3F`, `seq = 1`, `frameIndex = 0`, `captureTime_ns = 8122890122345`, `exposure_ns = 4000000`, `iso = 320.0`, `lensPosition = 0.62`, `fx/fy/cx/cy = 2871.3/2871.3/1921.4/1079.2`, `zoom = 1.0`, `width/height = 3840/2160`, `gravity = (0.01, -0.99, 0.05)`, `rotationRate = (0.0, 0.0, 0.0)`, `payloadBytes = 412000`.

### `header-depth.bin` (96 bytes)

`version = 3`, `stream = 0`, `kind = 4` (depth), `flags = 0x31` (bit0 recorded, bit4 K valid, bit5 IMU valid), `seq = 1241`, `frameIndex = 1234` (nearestRgbFrameIndex), `captureTime_ns = 8123456790123`, `exposure_ns = 0`, `iso = 0.0`, `lensPosition = 0.0`, `fx/fy/cx/cy = 239.275/239.275/160.117/89.933`, `zoom = 1.0`, `width/height = 320/180`, `gravity = (0.01, -0.99, 0.05)`, `rotationRate = (0.001, 0.0, -0.002)`, `payloadBytes = 14832`.

## Depth Payload Subheader (`AIMD`, `depth-payload.bin`)

For `FrameKind::Depth` (`kind = 4`), the `payloadBytes` bytes after the 96-byte `AIMF` header start with a 16-byte little-endian `AIMD` subheader (`struct.pack('<4sBBBBHHI', ...)`), followed by `payloadBytes - 16` bytes of raw or RFC 1950 zlib-compressed depth data.

| Offset | Type | Field | Notes |
|---|---|---|---|
| 0 | 4 bytes | `magic` | ASCII `AIMD` (`0x41 0x49 0x4D 0x44`) |
| 4 | u8 | `format` | `1` = row-major `uint16_le` millimetres (`0` = invalid); `2` = planar `uint16_le` mm followed by `uint8` confidence (`0..255`) |
| 5 | u8 | `compression` | `0` = raw little-endian, `1` = zlib RFC 1950 |
| 6 | u8 | `depthFlags` | bit0 filtered (`0` = raw/unfiltered, `1` = filtered), bit1 alignedToRgb (`1` = aligned to active RGB crop/FOV), bits 2-7 zero |
| 7 | u8 | `sourceKind` | `1` = `lidar`, `2` = `tof`, `3` = `stereo_mvs` |
| 8 | u16 | `width` | Depth grid width (matches `FrameHeader.width`, > 0) |
| 10 | u16 | `height` | Depth grid height (matches `FrameHeader.height`, > 0) |
| 12 | u32 | `uncompressedBytes` | Exact byte size of uncompressed data (`width * height * 2` for `format = 1`, `width * height * 3` for `format = 2`) |

### `depth-payload.bin` (40 bytes)

16-byte `AIMD` header (`format = 1`, `compression = 1` zlib, `depthFlags = 0x02` alignedToRgb unfiltered, `sourceKind = 1` lidar, `width = 4`, `height = 2`, `uncompressedBytes = 16`) followed by 24 bytes of RFC 1950 zlib-compressed `uint16_le` millimetre values `[1500, 1520, 0, 1800, 2100, 2150, 2200, 2250]` (pixel index 2 is `0` invalid).

## Capability Reports (`hello-*.json`)

Schema (all keys in order):

| Field | JSON type | Presence | Notes |
|---|---|---|---|
| `type` | string | required | `"hello"` |
| `app` | string | required | App semver |
| `protocol` | integer | required | Equals `PROTOCOL` (`3`) |
| `shared` | string | required | 7-char short SHA of AimationShared pin |
| `phoneId` | string | required | Stable UUID per install |
| `device` | object | required | `platform`, `model`, `os`, `name` (all required strings) |
| `clock` | string | required | `"sensor"` or `"unknown"` |
| `expires_days` | integer or null | required | Days until free Apple ID signature expires, or `null` |
| `lenses` | array of object | required | Each lens: `id` (string), `label` (string), `position` (string), `sensorOrientation_deg` (integer: `0`, `90`, `180`, or `270`), `focal35_mm` (integer), `modes` (array of `{w, h, fps}`), `shutter_ns` (`[min, max]`, optional), `iso` (`[min, max]`, optional), `focus` (string array), `whiteBalance` (string array), `stabilizationOff` (bool), `intrinsics` (string), `distortion` (bool), `torch` (bool), `depth` (optional object `{kind, modes: [{w, h, fps, depthW, depthH, maxDepthFps}]}` on depth-capable lenses, omitted otherwise) |
| `encoders` | array of object | required | Each encoder: `codec`, `profile`, `max` (`{w, h, fps, mbps}`) |
| `notUsedYet` | object | optional | `encoders`, `depth`, `multiCamera`, `lensPose`, `hdr10` |
| `imu` | object | required | `gravity` (bool), `gyro_hz` (integer) |
| `status` | array of string | required | Status groups the phone reports |

Golden files: `hello-iphone.json`, `hello-android.json`.

## Control Messages (`control-*.json`)

Key order and types below are exact.

### Handshake

- **`control-welcome.json`** and **`control-welcome-resume.json`**: PC response to `hello`.
  - Fields: `type` (`"welcome"`), `protocol` (integer), `shared` (string), `session` (32-hex string), `ackSeq` (uint64), `take` (string or null), `configure` (optional recovery object `{lens, w, h, fps, mbps, keyInterval_s, depth, [depthFps]}` when resuming an active take), `savedTakes` (array of string).

### Stateful PC -> Phone Commands (carry monotonic `cmdId`: uint64 >= 1)

- **`control-configure.json`**: `type`, `cmdId`, `lens`, `w`, `h`, `fps`, `mbps`, `keyInterval_s`, `depth` (bool, default `false`), optional `depthFps` (integer > 0, omitted when not specified or when `depth` is `false`).
- **`control-set.json`**: `type`, `cmdId`, optional `zoom`, `focus`, `shutter`, `iso`, `whiteBalance`, `torch`.
- **`control-record.json`**: `type`, `cmdId`, `take`, `autoLock` (bool).
- **`control-stop.json`**: `type`, `cmdId`, `take`.
- **`control-saved.json`**: `type`, `cmdId`, `take`.
- **`control-calibrate.json`**: `type`, `cmdId`, `active` (bool).
- **`control-uploadStart.json`**: `type`, `cmdId`, `take`, `ackSeq` (uint64), `window_bytes` (uint64).
- **`control-uploadAbort.json`**: `type`, `cmdId`, `take`.

### Terminal Phone -> PC Replies (carry `replyTo`: uint64 >= 1 or `null` for unsolicited pushes)

- **`control-cmdAck.json`** and **`control-cmdAck-error.json`**: `type` (`"cmdAck"`), `replyTo` (uint64 or null), `ok` (bool), optional `id`, `message`, `fix` (AImation error triple; required when `ok` is `false`).
- **`control-settings.json`** and **`control-settings-unsolicited.json`**: `type`, `replyTo`, `lens`, `w`, `h`, `fps`, `mbps`, `keyInterval_s`, `zoom`, `focus`, `shutter`, `iso`, `whiteBalance`, `stabilization`, `torch`, `depth` (bool), `depthFps` (integer, `0` when `depth` is `false`), `refused`.
- **`control-stopped.json`**: `type`, `replyTo`, `take`, `lastSeq` (uint64).
- **`control-error.json`**: `type`, `replyTo`, `id`, `message`, `fix`.

### Stateless Messages (no `cmdId` or `replyTo`)

- **`control-sync.json`**: `type`, `t0_ns`.
- **`control-synced.json`**: `type`, `t0_ns`, `t1_ns`, `t2_ns`.
- **`control-ack.json`**: `type`, `stream` (`0` live or `1` upload), `take`, `seq`.
- **`control-status.json`**: `type`, `fps`, `mbps`, `spool_s`, `dropped`, `thermal`, `battery`, `charging`, `freeStorage_mb`, `expires_days`.
- **`control-cue.json`**: `type`, `kind`, optional `count`, optional `duration_ms`.
- **`control-gyro.json`**: `type`, `samples` (`[[t_ns, x, y, z], ...]`).
- **`control-log.json`**: `type`, `t_ns`, `level`, `line`.
- **`control-takesList.json`**: `type`, `takes` (array of `{take, createdUtc, lens, w, h, fps, frames, duration_s, bytes, lastSeq, complete, [depthFrames], [depthKind]}`).
- **`control-uploadRequest.json`**: `type`, `take`.
- **`control-uploadMeta.json`**: `type`, `take`, `createdUtc`, `lens`, `sensorOrientation_deg` (`0|90|180|270`), `facing`, `w`, `h`, `fps`, `frames`, `lastSeq`, optional `depthFrames` (uint64), optional `depthKind` (string), `settings` (embedded `settings` object), `hello` (embedded `hello` object).

## Clock Sync (`sync-samples.json`)

Unchanged from v1: 8 round-trip samples with tie at `2100001` ns (indices 3 and 5), odd negative offset `-504222200030000`, and 30-sample drift fit (`slope_ppm = 20.019`, `tolerance_ppm = 2`).
