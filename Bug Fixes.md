# Scrubgnome-File: Bug Fixes

Fixed defects and known issues.

## v1.0.1 (2026-12-22)

**Fixed: hidden label in the Twig picture.** The application's picture carried a hidden content label (C2PA metadata). The label is removed; the picture is unchanged.

## v1.0 (2026-11-14)

**Fixed: iPhone M4A/MP4 audio could fail with "Something survived the scrub: Other tags"**
File borrows the video scrubber from Away from Home, and it had the same bug: iPhone files keep a small metadata block inside each track. The scrubber removed it, then reported the empty replacement block as leftover tags. Fixed the same way as in Away from Home.

**New: app icon.** On iPhone, add the app to the home screen again to see it.

**Fixed: release builds** now start for version tags written as `V1.0` as well as `v1.0` (phone keyboards capitalise the first letter).

**Fixed: offline cache** bumped so installed iPhone apps pick up the new files.

## Known issues

- **iPhone home-screen icon doesn't update** after an app update. iOS behaviour; add the app again from Safari.
- **Some PDFs are refused** (compressed personal fields or password protection). Use desktop Scrubgnome.
- **Old PDF versions** keep their (cleaned) structure; desktop Scrubgnome removes them.
- **No partial copy on failure:** if something survives, File skips that file rather than saving it.
- **OGG/Opus and WMA** aren't on the phone yet.

## Reporting a bug

Open a GitHub issue with the phone model, iOS or Android version, the file type and the exact message shown. **Do not attach the file**: it contains the data to be removed.

---
Author: kultrshok · MIT License · Generated with AI
