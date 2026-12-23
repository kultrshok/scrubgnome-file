# Scrubgnome-File

Scrubgnome-File removes hidden metadata from documents, PDFs and audio before they are sent. It is the document application of the Scrubgnome family: [Scrubgnome](https://github.com/kultrshok/scrubgnome) (desktop), [Scrubgnome-Face](https://github.com/kultrshok/scrubgnome-face) (photos) and [Scrubgnome Away from Home](https://github.com/kultrshok/scrubgnome-afh) (video).

1. **Pick** one or more files, or share them to "Scrub with Twig".
2. **Review** what each discloses: identity, location, time, software and hidden extras.
3. **Scrub & save** clean copies (`Download/Scrubgnome/` on Android). Names containing a date are replaced with random names.
4. **Share or upload** the clean copies.

| Edition | Description |
|---|---|
| Android app | A shell around the web application, with no internet permission |
| Web version (`web/`) | iPhone and other browsers; works offline once added to the home screen; its security policy blocks sending data |

See also the [FAQ](FAQ.md) and [Bug Fixes](Bug%20Fixes.md).

## Contents

- [Removed data](#removed-data)
- [PDF handling](#pdf-handling)
- [Android installation](#android-installation)
- [iPhone and web version](#iphone-and-web-version)
- [Building](#building)
- [Project layout](#project-layout)
- [License](#license)

## Removed data

| File type | Removed |
|---|---|
| **Word, Excel, PowerPoint** | author, "last modified by", company, manager, editing time, template and save-folder paths (often containing your Windows user name), account e-mails, printer names, preview thumbnail, revision IDs that link drafts, and GPS/time in pasted photos |
| **OpenDocument** (LibreOffice) | the same kinds of things: author, dates, editing time, printer, thumbnail, pasted photos |
| **PDF** | document info (author, creator app, dates) in **every saved version**, XMP metadata, document IDs, annotation authors and dates, attached files and their names, and EXIF hidden in embedded photos |
| **EPUB, ZIP** | file dates and owner info inside the zip; everything inside is cleaned too |
| **RTF, SVG** | author/company blocks; editor names and file paths |
| **MP3, M4A, FLAC, WAV, AIFF** | artist, dates, location, encoder, comments, cover art |
| **Photos** | handed to Scrubgnome-Face's scrubber (GPS, time, phone, serials, thumbnails…) |

**Retained:** comments and tracked changes; names on them become "Author" and dates are blanked. An e-book's title and author are content and are kept.

Each clean copy is re-scanned and is not saved if any data remains.

> [!NOTE]
> Only hidden data is removed. Names in the text, signatures and logos remain.

**Not supported on the phone:** OGG/Opus and WMA audio (use desktop Scrubgnome). Videos are handled by Away from Home.

## PDF handling

PDFs are cleaned in place: each hidden field is overwritten with a blank of the same length, so page content and file structure are unchanged.

> [!NOTE]
> A password-protected PDF, or one with personal fields in a compressed section, is refused. In PDFs with earlier saved versions, the hidden fields are cleaned but the old versions remain. Desktop Scrubgnome rewrites both cases fully.

## Android installation

Requires Android 10 or later with a current Android System WebView. No app store is needed.

1. Download the APK from **Releases**, or from **Actions** → newest successful **Build APK** run → **ScrubgnomeFile-apk** (a zip containing the APK).
2. Copy it to the phone, open it and allow installation from that application once.

## iPhone and web version

Requires iOS 16.4 or later.

1. Open `https://kultrshok.github.io/scrubgnome-file/` in Safari.
2. Select **Share → Add to Home Screen**.
3. Select **Pick files**, **Scrub all**, **Save / share**, then **Save to Files**.

## Building

GitHub Actions builds the APK on push (`.github/workflows/build-apk.yml`). Release signing uses the repository secrets `SG_KEYSTORE_B64`, `SG_KEYSTORE_PASS`, `SG_KEY_ALIAS` and `SG_KEY_PASS`; without them a debug APK is built. In Android Studio, open the folder, wait for Gradle sync and run with a phone connected.

The self-test requires Node 22+ and Python 3. It scrubs every sample in `tools/samples` and verifies the results independently. `tools/make_samples.py` regenerates the samples (fictitious identity; development tools listed inside).

Shell:

```bash
bash tools/selftest.sh
```

## Project layout

```
web/                          ← the app (both flavours)
├── index.html                ← one screen
├── js/file.js                ← the scrubber core (all formats)
├── js/zip.js                 ← tiny zip reader/writer (neutral dates, no extras)
├── js/face.js                ← photo scrubber, from Scrubgnome-Face
├── js/mp4.js                 ← MP4/M4A scrubber, from Scrubgnome Away from Home
├── js/app.js                 ← UI glue, Twig's voice
└── sw.js, manifest.webmanifest
app/src/main/java/com/kultrshok/scrubgnome/file/MainActivity.java   ← Android WebView shell
tools/                        ← selftest.sh, selftest.mjs, verify.py, make_samples.py, samples/
```
No third-party libraries anywhere. `web/js/file.js` + `zip.js` drop straight into other projects.

## License

MIT © kultrshok. See [LICENSE](LICENSE).

<sub>Generated with AI</sub>
