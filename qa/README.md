# Rig QA evidence (emulator, x86_64 AVD)

Captured 2026-12-03 with the platform-signed build of `feat/preview-tile-api` on the emulator rig
(Android 9, x86_64, no cameras), and the launcher branch against the mock PreviewTile service.

- `rig-platform-client.png` — platform-signed client: permission granted, `getApiVersion() -> 1`,
  `attach(16) -> -4 CAMERA_UNAVAILABLE` (expected without cameras).
- `rig-user-client-denied.png` — non-platform-signed client: bind refused with SecurityException,
  signature permission not granted.
- `launcher-card-left.png`, `launcher-card-right.png` — launcher home car card filled by the
  left/right side-camera feed (mock videos), whole card faded, rounded corners.
- `launcher-indicator-setting.png` — the launcher setting row.
