<p align="center"><img src="icon.png" width="112" alt="Koi logo"></p>
<h1 align="center">Koi</h1>
<p align="center">An offline PDF reader for Android.</p>
<p align="center"><a href="https://github.com/Spandan7724/koi-releases/releases/latest"><b>Download the latest APK</b></a></p>

<p align="center">
<img src="screenshots/library.png" width="24%" alt="Library with the current book and recent files">
<img src="screenshots/reading.png" width="24%" alt="A page with the controls hidden">
<img src="screenshots/controls.png" width="24%" alt="Page counter and reading controls">
<img src="screenshots/contents.png" width="24%" alt="Table of contents">
</p>

## Features

- **Resume where you stopped.** Koi saves the page, scroll position and zoom for each PDF, and reopens the last one when you start the app.
- **Scroll or swipe.** Switch between vertical scrolling and horizontal pages.
- **Get around quickly.** Type a page number, drag the counter, or use the contents and bookmarks. After a jump, one tap takes you back.
- **Find and copy text** in PDFs that contain real text. Scanned pages aren't converted to text.
- **Turn pages with the volume buttons** if you switch it on.
- **Browse folders** you choose, and search their PDFs by name.
- **Open locked PDFs.** Passwords are never saved.

<p align="center">
<img src="screenshots/bookmarks.png" width="24%" alt="Bookmarks">
<img src="screenshots/find.png" width="24%" alt="Finding a word in a PDF">
<img src="screenshots/copy.png" width="24%" alt="Selecting text to copy">
</p>

## Install

1. On your phone, download the `.apk` file from the [latest release](https://github.com/Spandan7724/koi-releases/releases/latest).
2. Open it. If Android asks, allow your browser or file manager to install apps.
3. Open Koi and tap **Open PDF**.

To update, install the newer APK over the old one. Your history and bookmarks stay.

## Requirements

Koi needs Android 9 or newer. Some features depend on PDF support in Android itself:

|                                       | Android 15 and newer | Android 12 to 14            | Android 9 to 11 |
| ------------------------------------- | -------------------- | --------------------------- | --------------- |
| Reading, contents, bookmarks, folders | Yes                  | Yes                         | Yes             |
| Find, copy, PDF links, locked PDFs    | Yes                  | With a recent system update | No              |

## Privacy

Koi has no internet permission, ads, accounts or tracking. Your files stay where they are. Reading history and bookmarks are stored only on your phone and are left out of Android backups, so uninstalling Koi deletes them.

## Verify the download

Each release includes a SHA-256 checksum. Official APKs are signed with this certificate:

```text
SHA-256: 87ac31913cdc89d037deced7f363b35974bd4efbefa9f9258f09d7e4457b4f01
```

## Problems and ideas

[Open an issue](https://github.com/Spandan7724/koi-releases/issues) with your phone model, Android version and what happened. Please don't attach private PDFs.

## About this repository

It holds Koi's releases, not its source code. Koi uses open-source libraries, listed in [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt).
