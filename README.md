# Watch Notify+

Preview project for Amazfit Balance 2 (LyonW).

## Repository contents
This repository currently contains project notes and validation documentation. The source archive and installable ZPK have **not** yet been uploaded as GitHub assets.

- [Development handoff](HANDOFF-0.10.8-alpha1.md)
- [Validation report](VALIDATION-0.10.8-alpha1.txt)

## Preview build
- App version: 0.10.8 Alpha 1 (version code 18)
- Zepp app ID: 19768516
- Target device source: 9568515 (LyonW)
- ZPK SHA-256: `bbcb2610789377464190bedc0a86f017b0525b988c4c6affb89978f395f72f58`

## Important installation note
Do not use previously generated QR codes for this preview. The QR currently present in the local handoff package resolves to an obsolete GitHub Pages hostname and is not a valid download link. A corrected installation QR must only be generated after the ZPK is uploaded to a verified public URL.

Physical-device recording and transfer have not yet been verified. The Android APK has not been rebuilt; do not replace an installed companion APK based on this source package.

Voice recordings are intended to remain local. The receiver validates Ogg Opus and stores accepted files in Android app-private storage.