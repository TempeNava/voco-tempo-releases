# Tempo

A faster, cleaner way to use the VOCO student portal: your timetable, grades, absences, homework and daybooks, with dark mode and
the things the portal does not do (school-year filters, charts, class comments, a streak page). Works in Chrome and as an Android app.

> Tempo is an independent student project. It is not made by or affiliated with VOCO / Tartu Rakenduslik Kolledž.

## Download

Get the latest files from **[Releases](../../releases/latest)**.

| File | What it is |
| --- | --- |
| `tempo-extension.zip` | The Chrome extension (also works in Edge, Brave and other Chromium browsers) |
| `tempo.apk` | The Android app |
| `SHA256SUMS.txt` | Checksums, to check that your download is the real file |

### Chrome extension
1. Download `tempo-extension.zip` and unzip it.
2. Open `chrome://extensions`, turn on **Developer mode** (top right).
3. Click **Load unpacked** and choose the unzipped folder.
4. Open the VOCO portal (`siseveeb.voco.ee`) and sign in as usual. Tempo takes over the page.

Chrome Web Store: _link coming soon_ (then updates install themselves).

### Android app
1. Download `tempo.apk` on your phone.
2. Open it. If Android asks, allow installing apps from your browser or file manager.
3. Updates: install the newer `tempo.apk` over the old one (it is signed with the same key, so your data stays).

### Check your download (optional)
```sh
sha256sum -c SHA256SUMS.txt
```

## Privacy

Your grades, timetable and other portal data stay on your device. The only things that reach Tempo's server are the optional account
(email, password hash), feedback you send, and class comments you post. Full details: see **PRIVACY.md** in this repository.

## Help and feedback

Use **More > Feedback** inside Tempo, or open an issue in this repository.

## Licence

Copyright (c) the Tempo author. All rights reserved. The files in the releases are free to install and use; the source code is not published
and may not be copied or redistributed.
