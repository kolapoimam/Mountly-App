# Changelog

## 1.0.1

- Fix a crash at launch on every Mac except the one that built the app.
  The bundled Plus Jakarta Sans fonts were loaded through SwiftPM's
  `Bundle.module`, which only finds its resource bundle at the `.app` root
  or the build machine's `.build` folder and traps otherwise.
- The release build now checks that the fonts are inside the app, and
  GitHub Actions builds the DMG on every app change.

## 1.0.0

First public release.

- Instant detection of external drives through Disk Arbitration
- NTFS read and write through macFUSE and NTFS-3G, with guided setup
- Automatic write checks for exFAT, FAT32, APFS and HFS+
- Clear drive states, including dirty and hibernated NTFS volumes
- Copy to and from drives with progress, conflict handling and cancel
- Safe eject for one or all drives
- Menu bar access, Diagnostics screen and Settings
