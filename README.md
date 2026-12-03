# UPCHUCK Android alpha downloads

Release-only distribution for the UPCHUCK Android client. Download the APK from
[Releases](https://github.com/Eidolon-34/UPCHUCK/releases).
This repository contains download documentation only; application/server source,
private infrastructure, credentials and user data are not distributed here.

## Alpha 5 — testing prerelease

- Android 8.0 / API 26 or newer; target API 34.
- Application ID: `app.upchuck.alpha`; versionCode: `5`; version: `0.1.0-alpha.5`.
- One normal **Share to UPCHUCK Alpha** target for text and links. Images,
  thumbnails and file attachments are unsupported; share a URL as text instead.
- Every save requires review and explicit confirmation to the selected Private
  destination. Cancel leaves the share unsaved. Nothing is sent automatically.
- No server address or account is built in. A compatible HTTPS service and an
  explicitly supplied account are required for sign-in/save; no hosted service
  or private-backend access is supplied with this download. Use normal TLS trust;
  do not install a CA or disable certificate checks for this test.
- Only the Internet permission is requested. No media/account/SMS/contact/storage
  reading permission, background service, analytics SDK or Signal transport.

Verified in a disposable offline AOSP API 26 emulator: install/cold launch, real
Android text/link chooser receive, explicit Cancel, empty reopen, and encrypted
local receipt setup/reopen. Isolated backend/session/receipt fixtures also pass.
Physical-phone sign-in/save/sign-out, uncertain real-network recovery, image
support, broad Android compatibility and production readiness are not established.
This prerelease is for testing, not a stable launch. It uses a test signing identity;
production upgrade compatibility is not promised. It installs separately from
an earlier preview with a different application ID.

## Install and test

1. Download `UPCHUCK-Alpha-0.1.0-alpha.5.apk` and verify `SHA256SUMS.txt`.
2. Open the APK with Android's installer, then open **UPCHUCK Alpha**.
3. Enable local receipt recovery when prompted. For the first test, use harmless
   text/links and an approved disposable account. Never enter an unrelated real
   account password or private data.
4. From the browser's normal Share menu, choose **Share to UPCHUCK Alpha** with
   URL/text only. Check the draft and the displayed destination before Save.
5. If a save is held or unconfirmed, preserve app data and check its original
   receipt after signing in to the same verified account. **Do not resend,
   reinstall or clear app data to resolve uncertainty.**

APK SHA-256:
`76c8332794a59efce387ee6bf6690342e7cfd82ce3bc6215269678f629e40d93`

Signing certificate SHA-256:
`cd2288638b84b05eb2909bb50f71fe18b36764bf680458a9dcb22839d29fdc11`

GitHub's automatic source-code archives for this tag contain only this README.
They are not the application or backend source.
