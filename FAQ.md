# Scrubgnome-File: FAQ

Document application (Android and web).

## General

**Removed data**
Author and "last modified by" names, company, editing time, save-folder paths (which often include the Windows user name), printer names, preview thumbnails, revision IDs, and GPS or time data in pasted photos.

**Uploads**
None. The web page's security policy blocks sending data; the Android app has no internet permission.

**Formats**
Word, Excel, PowerPoint, OpenDocument, PDF, EPUB, ZIP, RTF, SVG, MP3, M4A, FLAC, WAV, AIFF and photos (through the Scrubgnome-Face scrubber). OGG/Opus and WMA are not supported on the phone. Videos are handled by Away from Home.

**Comments and tracked changes**
Retained. Names become "Author" and dates are blanked.

**E-book title and author**
Retained; they are content of the book.

**Renamed files**
Names containing a date are replaced with random names.

## PDF

**A PDF is refused**
PDFs are cleaned in place by overwriting each hidden field with a blank of the same length. Password-protected PDFs, and PDFs with personal fields in compressed sections, cannot be cleaned this way and are not saved. Desktop Scrubgnome rewrites them.

**Earlier saved versions**
Their hidden fields are cleaned, but the versions remain in the file. Desktop Scrubgnome removes them.

## iPhone and web version

**Installation**
Open `https://kultrshok.github.io/scrubgnome-file/` in Safari and select **Share → Add to Home Screen**. It works offline after the first visit. Requires iOS 16.4 or later.

**Saving clean copies**
Select **Save / share → Save to Files**.

**Home-screen icon after an update**
iOS does not refresh home-screen icons. Delete the home-screen application and add it again from Safari.

## Android

**Installation**
Download the APK from **Releases** (or **Actions → latest Build APK → Artifacts**), open it and allow installation once. Requires Android 10 or later with a current Android System WebView. Clean copies are saved to `Download/Scrubgnome/`.

## Limits

**Anonymity**
Only hidden data is removed. Names in the text, signatures, letterheads and logos remain.

---
Author: kultrshok · MIT License · Generated with AI
