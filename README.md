# Lynx Day releases

Release APKs of Lynx Day, a personal task agenda for Android. Source code is private.

The app updates itself from the latest release here. Each release carries the APK, `version.json` and its Ed25519 signature `version.json.sig`. This repo holds nothing else: no source code, keys or user data.

## Verify an APK

Every APK is signed with the same upload key. Its certificate SHA-256 is:

```
6118aa4feebf22bf69e2e669b26f9b029783574f2cedf89def7cafc9d164d44a
```

Check a download with `apksigner verify --print-certs lynxday-<version>.apk`.
