# AImation Phone Link Golden Bytes

This folder holds the golden test vectors for the AImation phone link. Both AImation (`fixtures/shared/phone-link/`) and AimationCamera (`shared/phone-link/`) pin the same commit of this repository and test their encoders, decoders, and clock math against these exact bytes.

## Rules

- **Versioning**: A change to a byte layout or a required field raises `PROTOCOL`. A new optional field or a new example file does not.
- **Exact JSON text contract**: Writers emit compact JSON (no spaces outside strings, no trailing newline). AImation writes the exact text of `control-*.json`, and AimationCamera writes the exact text of `hello-*.json`. Key order and number spelling are part of the contract: integers have no decimal point (`1`, `320`, never `1.0`), floating-point numbers use shortest standard representation (`0.3`, `1.0`, `0.0`, never `0.30`). Field names are camelCase with a unit suffix (`_ns`, `_s`, `_ms`, `_mb`, `_mm`, `_hz`).
- **Bytes preserved**: `.gitattributes` sets `* -text` so git never rewrites line endings.
- **QR address and WebSocket endpoints**:
  - QR URL: `https://<pc ipv4>:47613/?key=<link key>&fp=<sha256 of the certificate's DER, 64 lowercase hex>&v=1`
  - Control socket: `wss://<pc ipv4>:47614/control?key=<key>`
  - Media socket: `wss://<pc ipv4>:47614/media?key=<key>`
  - The link key is valid until the camera closes on the PC.

## `PROTOCOL`

One byte: `1` (no newline).

## Frame Header (`.bin`)

96 bytes, little-endian (`struct.pack('<4sBBBBQQqI7f2H6fI', ...)`), followed on the media socket by `payloadBytes` of H.264 Annex B in the same WebSocket binary message. Each `f32` is the nearest IEEE 754 binary32 to the decimal listed.

| Offset | Type | Field | Notes |
|---|---|---|---|
| 0 | 4 bytes | `magic` | ASCII `AIMF` (`0x41 0x49 0x4D 0x46`) |
| 4 | u8 | `version` | Equals `PROTOCOL` (`1`) |
| 5 | u8 | `stream` | `0` = main camera |
| 6 | u8 | `kind` | `0` parameter sets (SPS+PPS), `1` key frame, `2` delta frame, `3` end of take |
| 7 | u8 | `flags` | bit0 recorded, bit1 exposure locked, bit2 focus locked, bit3 white balance locked, bit4 K valid, bit5 IMU valid, bits 6-7 zero |
| 8 | u64 | `seq` | Counts every media message from 1 |
| 16 | u64 | `frameIndex` | Counts camera frames from 0; a gap is a dropped camera frame |
| 24 | i64 | `captureTime_ns` | Phone steady clock |
| 32 | u32 | `exposure_ns` | Exposure duration in nanoseconds |
| 36 | f32 | `iso` | Sensor ISO (f32 in binary header; control JSON uses integer ISO) |
| 40 | f32 | `lensPosition` | Focus lens position |
| 44 | 4 x f32 | `fx`, `fy`, `cx`, `cy` | Intrinsics in pixels of this frame |
| 60 | f32 | `zoom` | Zoom factor |
| 64 | 2 x u16 | `width`, `height` | Frame dimensions in pixels |
| 68 | 3 x f32 | `gravity` | Unit vector down in phone frame `(x, y, z)` |
| 80 | 3 x f32 | `rotationRate` | Angular velocity in rad/s `(x, y, z)` |
| 92 | u32 | `payloadBytes` | Length of H.264 Annex B payload following this header |

### `header-delta.bin` (96 bytes)

| Field | Value |
|---|---|
| `magic` | `AIMF` |
| `version` | `1` |
| `stream` | `0` |
| `kind` | `2` (delta frame) |
| `flags` | `0x37` (recorded, exposure locked, focus locked, K valid, IMU valid) |
| `seq` | `1240` |
| `frameIndex` | `1234` |
| `captureTime_ns` | `8123456789012` |
| `exposure_ns` | `4000000` |
| `iso` | `320.0` |
| `lensPosition` | `0.62` |
| `fx`, `fy`, `cx`, `cy` | `2871.3`, `2871.3`, `1921.4`, `1079.2` |
| `zoom` | `1.0` |
| `width`, `height` | `3840`, `2160` |
| `gravity` | `0.01`, `-0.99`, `0.05` |
| `rotationRate` | `0.001`, `0.0`, `-0.002` |
| `payloadBytes` | `183211` |

### `header-key.bin` (96 bytes)

| Field | Value |
|---|---|
| `magic` | `AIMF` |
| `version` | `1` |
| `stream` | `0` |
| `kind` | `1` (key frame) |
| `flags` | `0x3F` (all 6 flags set) |
| `seq` | `1206` |
| `frameIndex` | `1200` |
| `captureTime_ns` | `8122890122345` |
| `exposure_ns` | `4000000` |
| `iso` | `320.0` |
| `lensPosition` | `0.62` |
| `fx`, `fy`, `cx`, `cy` | `2871.3`, `2871.3`, `1921.4`, `1079.2` |
| `zoom` | `1.0` |
| `width`, `height` | `3840`, `2160` |
| `gravity` | `0.01`, `-0.99`, `0.05` |
| `rotationRate` | `0.0`, `0.0`, `0.0` |
| `payloadBytes` | `912345` |

### `header-end.bin` (96 bytes)

| Field | Value |
|---|---|
| `magic` | `AIMF` |
| `version` | `1` |
| `stream` | `0` |
| `kind` | `3` (end of take) |
| `flags` | `0x01` (recorded) |
| `seq` | `2461` |
| `frameIndex` | `2400` |
| `captureTime_ns` | `8143456789012` |
| `exposure_ns` | `0` |
| `iso` | `0.0` |
| `lensPosition` | `0.0` |
| `fx`, `fy`, `cx`, `cy` | `0.0`, `0.0`, `0.0`, `0.0` |
| `zoom` | `0.0` |
| `width`, `height` | `0`, `0` |
| `gravity` | `0.0`, `0.0`, `0.0` |
| `rotationRate` | `0.0`, `0.0`, `0.0` |
| `payloadBytes` | `0` |

## Capability Reports (`hello-*.json`)

Schema (all keys in order):

| Field | JSON type | Presence | Notes |
|---|---|---|---|
| `type` | string | required | `"hello"` |
| `app` | string | required | App semver |
| `protocol` | integer | required | Equals `PROTOCOL` |
| `shared` | string | required | 7-char short SHA of AimationShared pin |
| `phoneId` | string | required | Stable UUID per install |
| `device` | object | required | `platform` (string, required), `model` (string, required), `os` (string, required), `name` (string, required) |
| `clock` | string | required | `"sensor"` or `"unknown"` |
| `expires_days` | integer or null | required | Days until free Apple ID signature expires, or `null` |
| `lenses` | array of object | required | Each lens: `id` (string, required), `label` (string, required), `position` (string, required), `focal35_mm` (integer, required), `modes` (array of object, required: `w` integer, `h` integer, `fps` array of integer, all required), `shutter_ns` (array of 2 integers `[min, max]`, optional), `iso` (array of 2 integers `[min, max]`, optional), `focus` (array of string, required), `whiteBalance` (array of string, required), `stabilizationOff` (bool, required), `intrinsics` (string, required), `distortion` (bool, required), `torch` (bool, required) |
| `encoders` | array of object | required | Each encoder: `codec` (string, required), `profile` (string, required), `max` (object, required: `w` integer, `h` integer, `fps` integer, `mbps` integer, all required) |
| `notUsedYet` | object | optional | `encoders` (array of object, optional: `codec` string, `profile` string, both required), `depth` (object, optional: `kind` string, `w` integer, `h` integer, `fps` integer, all required), `multiCamera` (array of array of string, optional), `lensPose` (bool, optional), `hdr10` (bool, optional) |
| `imu` | object | required | `gravity` (bool, required), `gyro_hz` (integer, required) |
| `status` | array of string | required | Status groups the phone reports |

### `hello-iphone.json`

Full capability report for an iPhone with three back lenses (`back-wide`, `back-tele`, `back-ultrawide`), manual shutter/ISO/focus, per-frame intrinsics, H.264 High up to 3840x2160 at 60 fps / 120 Mbps, `notUsedYet` fields, 100 Hz gyro + gravity, and status fields.

```json
{"type":"hello","app":"0.1.0","protocol":1,"shared":"a1b2c3d","phoneId":"6f1c2a4e-8b3d-4f6a-9c2e-1d7b5a3e9f10","device":{"platform":"ios","model":"iPhone14,2","os":"26.1","name":"iPhone"},"clock":"sensor","expires_days":6,"lenses":[{"id":"back-wide","label":"Wide 1x","position":"back","focal35_mm":26,"modes":[{"w":1920,"h":1080,"fps":[30,60,120]},{"w":3840,"h":2160,"fps":[30,60]}],"shutter_ns":[20000,333333333],"iso":[32,3072],"focus":["auto","locked","position"],"whiteBalance":["auto","locked"],"stabilizationOff":true,"intrinsics":"per-frame","distortion":false,"torch":true},{"id":"back-tele","label":"Telephoto 3x","position":"back","focal35_mm":77,"modes":[{"w":1920,"h":1080,"fps":[30,60]},{"w":3840,"h":2160,"fps":[30,60]}],"shutter_ns":[20000,333333333],"iso":[32,2048],"focus":["auto","locked","position"],"whiteBalance":["auto","locked"],"stabilizationOff":true,"intrinsics":"per-frame","distortion":false,"torch":true},{"id":"back-ultrawide","label":"Ultra Wide 0.5x","position":"back","focal35_mm":13,"modes":[{"w":1920,"h":1080,"fps":[30,60]},{"w":3840,"h":2160,"fps":[30]}],"shutter_ns":[20000,333333333],"iso":[40,2560],"focus":["auto","locked","position"],"whiteBalance":["auto","locked"],"stabilizationOff":true,"intrinsics":"per-frame","distortion":false,"torch":true}],"encoders":[{"codec":"h264","profile":"high","max":{"w":3840,"h":2160,"fps":60,"mbps":120}}],"notUsedYet":{"encoders":[{"codec":"hevc","profile":"main"}],"depth":{"kind":"lidar","w":320,"h":240,"fps":30},"multiCamera":[["back-wide","back-tele"],["back-wide","back-ultrawide"]],"lensPose":true,"hdr10":true},"imu":{"gravity":true,"gyro_hz":100},"status":["thermal","battery","storage"]}
```

### `hello-android.json`

Capability report for a phone without manual shutter/ISO controls (`shutter_ns` and `iso` omitted means the phone lacks them), `clock` `"unknown"`, `expires_days` `null`, single back lens `"0"`, `intrinsics` `"none"`, `stabilizationOff` `false`, H.264 High up to 1920x1080 at 60 fps / 40 Mbps, 200 Hz gyro + gravity.

```json
{"type":"hello","app":"0.1.0","protocol":1,"shared":"a1b2c3d","phoneId":"0b9e7d1c-2f4a-4c8e-b6d3-5a1f9e2c7b40","device":{"platform":"android","model":"Pixel 7","os":"16","name":"Pixel"},"clock":"unknown","expires_days":null,"lenses":[{"id":"0","label":"Back","position":"back","focal35_mm":24,"modes":[{"w":1280,"h":720,"fps":[30,60]},{"w":1920,"h":1080,"fps":[30]}],"focus":["auto"],"whiteBalance":["auto","locked"],"stabilizationOff":false,"intrinsics":"none","distortion":false,"torch":true}],"encoders":[{"codec":"h264","profile":"high","max":{"w":1920,"h":1080,"fps":60,"mbps":40}}],"notUsedYet":{"encoders":[{"codec":"hevc","profile":"main"}]},"imu":{"gravity":true,"gyro_hz":200},"status":["thermal","battery","storage"]}
```

## Control Messages (`control-*.json`)

One file per message, named by its `type`. Key order and types below are exact.

- **`control-welcome.json`**: PC response to `hello`.
  - Fields: `type` (string, required: `"welcome"`), `protocol` (integer, required), `shared` (string, required), `ackSeq` (integer, required: last `seq` PC wrote for this `phoneId`, `0` for none), `take` (string or null, required: active take name or `null`).
  ```json
  {"type":"welcome","protocol":1,"shared":"a1b2c3d","ackSeq":0,"take":null}
  ```
- **`control-configure.json`**: PC selects lens, resolution, frame rate, bitrate, and key-frame interval.
  - Fields: `type` (string, required: `"configure"`), `lens` (string, required), `w` (integer, required), `h` (integer, required), `fps` (integer, required), `mbps` (integer, required), `keyInterval_s` (integer, required).
  ```json
  {"type":"configure","lens":"back-wide","w":3840,"h":2160,"fps":60,"mbps":80,"keyInterval_s":1}
  ```
- **`control-set.json`**: PC adjusts live controls.
  - Fields: `type` (string, required: `"set"`), `zoom` (number, optional), `focus` (object, optional: `mode` string required `"auto"`/`"locked"`/`"position"`, `position` number optional, required when `mode` is `"position"`), `shutter` (object, optional: `mode` string required `"auto"`/`"cap"`/`"fixed"`, `cap_s` number optional, required when `mode` is `"cap"`, `fixed_s` number optional, required when `mode` is `"fixed"`), `iso` (object, optional: `mode` string required `"auto"`/`"fixed"`, `iso` integer optional, required when `mode` is `"fixed"`), `whiteBalance` (object, optional: `mode` string required `"auto"`/`"locked"`), `torch` (bool, optional).
  ```json
  {"type":"set","zoom":1.0,"focus":{"mode":"locked"},"shutter":{"mode":"cap","cap_s":0.004},"iso":{"mode":"auto"},"whiteBalance":{"mode":"locked"},"torch":false}
  ```
- **`control-settings.json`**: Phone reports applied settings and any refused fields.
  - Fields: `type` (string, required: `"settings"`), `lens` (string, required), `w` (integer, required), `h` (integer, required), `fps` (integer, required), `mbps` (integer, required), `keyInterval_s` (integer, required), `zoom` (number, required), `focus` (object, required: `mode` string required, `position` number optional), `shutter` (object, required: `mode` string required, `cap_s` number optional, `fixed_s` number optional, `now_s` number optional), `iso` (object, required: `mode` string required, `iso` integer optional, `now` integer optional; control JSON reports integer ISO, while the binary frame header packs f32), `whiteBalance` (object, required: `mode` string required), `stabilization` (string, required), `torch` (bool, required), `refused` (array of object, required: each `field` string required, `asked` integer/number/string/bool required, `reason` string required).
  ```json
  {"type":"settings","lens":"back-wide","w":3840,"h":2160,"fps":60,"mbps":80,"keyInterval_s":1,"zoom":1.0,"focus":{"mode":"locked","position":0.62},"shutter":{"mode":"cap","cap_s":0.004,"now_s":0.004},"iso":{"mode":"auto","now":320},"whiteBalance":{"mode":"locked"},"stabilization":"off","torch":false,"refused":[{"field":"fps","asked":120,"reason":"This lens gives 120 fps only at 1920x1080."}]}
  ```
- **`control-record.json`**: PC starts recording a take.
  - Fields: `type` (string, required: `"record"`), `take` (string, required).
  ```json
  {"type":"record","take":"take-20261218-101500"}
  ```
- **`control-stop.json`**: PC stops recording a take.
  - Fields: `type` (string, required: `"stop"`), `take` (string, required).
  ```json
  {"type":"stop","take":"take-20261218-101500"}
  ```
- **`control-stopped.json`**: Phone confirms recording stopped and names `lastSeq` (the `seq` of the `end of take` media message).
  - Fields: `type` (string, required: `"stopped"`), `take` (string, required), `lastSeq` (integer, required).
  ```json
  {"type":"stopped","take":"take-20261218-101500","lastSeq":2461}
  ```
- **`control-saved.json`**: PC confirms all bytes through `lastSeq` are written to disk.
  - Fields: `type` (string, required: `"saved"`), `take` (string, required).
  ```json
  {"type":"saved","take":"take-20261218-101500"}
  ```
- **`control-sync.json`**: PC sends its steady clock `t0_ns`.
  - Fields: `type` (string, required: `"sync"`), `t0_ns` (integer, required).
  ```json
  {"type":"sync","t0_ns":512345600000000}
  ```
- **`control-synced.json`**: Phone echoes `t0_ns` with receive time `t1_ns` and send time `t2_ns` on the phone's steady clock.
  - Fields: `type` (string, required: `"synced"`), `t0_ns` (integer, required), `t1_ns` (integer, required), `t2_ns` (integer, required).
  ```json
  {"type":"synced","t0_ns":512345600000000,"t1_ns":8123400000000,"t2_ns":8123400050000}
  ```
- **`control-ack.json`**: PC acknowledges the highest contiguous media `seq` written.
  - Fields: `type` (string, required: `"ack"`), `seq` (integer, required).
  ```json
  {"type":"ack","seq":1240}
  ```
- **`control-status.json`**: Phone periodic status.
  - Fields: `type` (string, required: `"status"`), `fps` (number, required), `mbps` (number, required), `spool_s` (number, required), `dropped` (integer, required), `thermal` (string, required: `"nominal"`/`"fair"`/`"serious"`/`"critical"`), `battery` (number, required), `charging` (bool, required), `freeStorage_mb` (integer, required), `expires_days` (integer or null, required).
  ```json
  {"type":"status","fps":59.9,"mbps":78.4,"spool_s":0.0,"dropped":0,"thermal":"nominal","battery":0.81,"charging":false,"freeStorage_mb":51234,"expires_days":6}
  ```
- **`control-cue.json`**: PC sends on-screen cue.
  - Fields: `type` (string, required: `"cue"`), `kind` (string, required: `"countdown"`/`"start"`/`"stop"`), `count` (integer, optional; present for `"countdown"`), `duration_ms` (integer, optional; present for `"countdown"`).
  ```json
  {"type":"cue","kind":"countdown","count":3,"duration_ms":600}
  ```
- **`control-calibrate.json`**: PC toggles calibration mode.
  - Fields: `type` (string, required: `"calibrate"`), `active` (bool, required).
  ```json
  {"type":"calibrate","active":true}
  ```
- **`control-gyro.json`**: Phone sends batches of `[t_ns, x, y, z]` (rad/s, phone frame) during calibration.
  - Fields: `type` (string, required: `"gyro"`), `samples` (array of 4-element array `[t_ns: integer, x: number, y: number, z: number]`, required).
  ```json
  {"type":"gyro","samples":[[8123400000000,0.01,-0.02,0.3],[8123410000000,0.01,-0.02,0.31]]}
  ```
- **`control-log.json`**: Phone forwards a log line.
  - Fields: `type` (string, required: `"log"`), `t_ns` (integer, required), `level` (string, required: `"debug"`/`"info"`/`"warn"`/`"error"`), `line` (string, required).
  ```json
  {"type":"log","t_ns":8123400000000,"level":"info","line":"camera started 3840x2160 at 60 fps"}
  ```
- **`control-error.json`**: Structured error with `id`, `message`, and `fix`.
  - Fields: `type` (string, required: `"error"`), `id` (string, required), `message` (string, required), `fix` (string, required).
  ```json
  {"type":"error","id":"camera.app.protocol","message":"The phone app speaks link protocol 2, and AImation speaks 1.","fix":"Update AImation."}
  ```

## Clock Sync (`sync-samples.json`)

Schema:
- `samples` (array of object, required): each `t0_ns` (integer, required), `t1_ns` (integer, required), `t2_ns` (integer, required), `t3_ns` (integer, required).
- `expected` (object, required): `kept` (integer, required), `offset_ns` (integer, required), `roundTrip_ns` (integer, required).
- `drift` (object, required): `samples` (array of object, required: `t0_ns` integer, `offset_ns` integer, both required), `expected` (object, required: `slope_ppm` number, `tolerance_ppm` integer, both required).

Values:
1. **`samples` + `expected`**: 8 round-trip samples where `t0_ns` and `t3_ns` are on the PC steady clock and `t1_ns` and `t2_ns` are on the phone steady clock.
   - `roundTrip_ns = (t3_ns - t0_ns) - (t2_ns - t1_ns)`
   - `offset_ns = ((t1_ns - t0_ns) + (t2_ns - t3_ns)) / 2` (phone minus PC, integer division toward zero)
   - `kept` is the index of the sample with the smallest `roundTrip_ns` (first index on a tie).
   - Round trips span 2.1 ms to 8.2 ms, with a tie at `2100001` ns at indices 3 and 5. For sample 3, `(t1_ns - t0_ns) + (t2_ns - t3_ns) = -1008444400060001` (odd and negative), so integer division toward zero gives `-504222200030000` (distinct from floor division `-504222200030001`):
     - `expected.kept`: `3`
     - `expected.offset_ns`: `-504222200030000`
     - `expected.roundTrip_ns`: `2100001`
2. **`drift`**: 30 kept samples spaced by 2 s over a 60 s window (`t0_ns` from `512345600000000` to `512403600000000`), generated with true drift `+20 ppm` and deterministic noise within `+/- 0.5 ms`.
   - Ordinary least-squares fit of `offset_ns` over `t0_ns` gives `slope_ppm = 20.019` (within `tolerance_ppm = 2`).
