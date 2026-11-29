# Tonal 1.0

An unofficial, updated fork of Minima Player by BKR APPS, revived for current Android versions. Full credit for the original design goes to BKR APPS. See NOTICE.md for details.

## Download

- **Tonal-1.0.apk**, signed with the Tonal release key.
- **SHA-256:** `PASTE_HASH_HERE`
- Requires Android 7.0 (API 24) or newer.

## Install

1. Download the APK on your phone.
2. Open it and allow installs from your browser or file manager when Android asks.
3. On first start, allow access to your music. Notification and phone-state permissions are optional.

If you built a debug version yourself, uninstall it first. Later releases install over this one.

## What's in it

- Works on current Android, including fresh installs with the right permissions.
- Open With: choose a song in a file manager and Tonal plays it, even if "skip short songs" would normally hide it.
- Synced lyrics from LRCLIB, with a lyrics folder option.
- Online lookup for missing artwork and album details.
- Direct reading of FAT32 USB drives.
- Redesigned Home: albums, folders, artists, genres, with NEW / A-Z / All views, plus landscape layouts.
- The vinyl-style player, equalizer, notification and lock-screen controls.

## Known issues

- USB reading only works with FAT32 drives and can be slow on the first scan of a large drive.
- On Android 11 and newer, `.lrc` files beside songs are only found after choosing your music folder in Settings → Player → Lyrics folder.
- A brief visual glitch can occasionally appear when returning from the player.

## Reporting problems

Open an issue and include your phone, Android version and, if you can, a log (`adb logcat -d`). Suggestions are welcome.

Tonal is a non-commercial project, provided as is. If you are a rights holder and want anything changed or removed, please get in touch.
