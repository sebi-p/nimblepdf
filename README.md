# NimblePDF

A private PDF toolkit that runs entirely on your device. No uploads, no server, no tracking: edit
text, organise pages, sign, fill and build forms, convert, protect and shrink PDFs, offline.

NimblePDF is free to use. This repository holds its downloads and its web version; the source code
is not public.

## Use it

- **In the browser:** https://sebi-p.github.io/nimblepdf/ (Chrome, Edge or Safari). It works
  offline once loaded, and can be installed as an app from the browser.
- **On a Mac (Apple Silicon):** download the `.dmg` from
  [Releases](https://github.com/sebi-p/nimblepdf/releases/latest), open it and drag NimblePDF to
  Applications.

The Mac app is not signed by Apple, so macOS asks before opening it the first time:

1. Open NimblePDF from Applications. macOS says it cannot be verified: click **Done** (or
   **Cancel**).
2. Open **System Settings ▸ Privacy & Security**, scroll down to "NimblePDF was blocked", and click
   **Open Anyway**.
3. Open NimblePDF again and confirm with **Open**. After that it opens normally.

On macOS 14 and earlier, right-clicking NimblePDF and choosing **Open** also works. If its icon
stays in the Dock without a window, macOS's confirmation got stuck: restart the Mac, then repeat
steps 2 and 3.

## Privacy

NimblePDF collects nothing. Files are read and changed on your device and never uploaded; saved
signatures stay on the device. The only downloads are NimblePDF's own engines and fonts, the first
time a tool needs them.

## Licence

Free to use and to share unchanged: see [LICENSE](LICENSE). The libraries it includes keep their
own licences, listed in the app under About ▸ Full licence texts. Versions 1.3.2 and 1.4.0 were
published under the GNU Affero General Public License 3.0 and stay under it.
