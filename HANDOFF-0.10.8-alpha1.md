# Watch Notify+ — handoff 0.10.8 Alpha 1

Date: 2026-12-18

## Current state
- Watch target: Amazfit Balance 2 LyonW, Zepp OS API 4.2, appId 19768516, deviceSource 9568515.
- Watch app: 0.10.8 Alpha 1, version code 18.
- Android companion source: local.watchnotify, existing distributed APK remains 0.8.0; no new APK was built.
- Preview bundle: releases/Watch-Notify-0.10.8-alpha1-preview-LyonW.zab.

## Implemented in this iteration
Watch sendFile() sends data://wn-voice.opus to the Zepp companion. Companion onReceivedFile() waits for transferred, reads the temporary file, then posts its binary bytes to the existing authenticated Android loopback listener at /voice. Android validates the Ogg Opus container, calculates SHA-256, and stores it in Android app-private storage under a content-addressed filename. At most 20 files are retained. The watch receives success/failure status callbacks.

## Hardware checks still required
1. Record a short voice note on Balance 2 and play it locally.
2. Tap “Отправить на телефон”.
3. Confirm the Zepp companion receives the file and the Android bridge reports voice.saved.
4. Confirm the Android app-private files/voice/ directory contains a .opus file whose SHA-256 appears in its filename.
5. If format validation fails, inspect the actual recorder container; the receiver currently accepts only Ogg Opus (OggS + OpusHead).

## Next work
- Verify on physical hardware and adjust container detection only from observed file bytes.
- Add a recordings list and safe export/share from Android app-private storage.
- Add explicit deletion controls and retention settings.
- Only then investigate speech-to-text; keep it local unless the user explicitly opts into a third-party service.
- Do not replace the installed Android APK until signing-key compatibility is resolved.