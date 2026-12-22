# Instagram DM Viewer

A private, offline viewer for exported Instagram Direct Message conversations. Import one or many Instagram chat `.txt` files and read them in a familiar Instagram-inspired inbox and DM layout — directly in your browser.

**100% client-side · Single HTML file · No backend · No external dependencies**

## Interface and features

- **Instagram-inspired layout:** narrow navigation rail, inbox column, conversation header, profile-style avatars, compact message groups, date separators, and a read-only composer.
- **Dark and light themes:** dark mode by default; the theme preference is remembered locally in your browser.
- **Multi-file and folder import:** choose multiple `.txt` files, load a folder, or drag and drop files/folders into the page.
- **Inbox search:** filter conversations by their cleaned filename or username.
- **Starred conversations:** pin important chats to a local Starred filter. Favorites are stored in localStorage on your device.
- **Participant direction control:** choose which sender is “Me” so their messages appear on the right. Use **Swap sides** to switch participants.
- **In-chat search:** search message text, highlight all matches, and step through them with Previous/Next or Enter / Shift+Enter.
- **Conversation details:** inspect participants, source filename, message count, and the first/last parsed message timestamps.
- **Export conversation:** download the parsed conversation as a text file.
- **Copy message:** right-click a message bubble to copy its text.
- **Navigation:** jump to the top or bottom of a conversation.
- **Preserved content:** multiline messages, blank continuation lines, and emoji are retained as text.

## Run locally

1. Download [`index.html`](./index.html) from this repository (or clone the repository).
2. Open `index.html` in a recent version of Chrome, Brave, Safari, or Edge.
3. Choose **Upload chats** for multiple TXT files or **Folder** to load an entire export directory.
4. Open a conversation from the inbox. Adjust the **Me** selector if the right/left message direction is reversed.

No installation, build process, or local server is required.

## Publish with GitHub Pages

This is a static single-file application. GitHub Pages can serve it directly from the root of `main`.

1. Open **Settings → Pages** in this repository.
2. Under **Build and deployment**, select **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. When the Pages deployment completes, use the site URL displayed in the Pages settings. The expected URL is:

   `https://siddhantkrishna.github.io/instagram-dm-viewer/`

GitHub Pages must be enabled in repository settings before the URL is available.

## Parser and supported formats

The parser prioritizes Instagram's common timestamp-first TXT layout:

```text
2025-03-12 19:42:10 UTC+05:30 - account_name: Hello
2025-03-12 19:42:14 UTC+05:30 - You: Hi!
```

It also supports bracketed timestamps, common day/month numeric timestamps, month-name timestamps, and a timestamp / sender / message pipe-separated layout.

- ISO-style timestamps with explicit UTC offsets (such as `UTC+05:30`) are interpreted with that offset.
- The first `: ` after the timestamp separates the sender from the message; later colons remain part of the message.
- Timestamped export notices that do not contain a sender separator are retained as system rows.
- Lines that do not begin a recognized message are appended to the previous message, preserving multiline content. Unrecognized non-empty lines at the beginning of a file are displayed as system messages.

Instagram export formats can vary by account, locale, and export version. The original sample format was not supplied when this application was created, so the parser supports common patterns rather than claiming compatibility with every export variant. For a format that is not recognized, update `parseDate()` and `detect()` in `index.html` using a few real, anonymized lines from that export.

## Privacy and limitations

- TXT files are read in the browser using the FileReader API. The app does not upload chat data to a server.
- The app has no backend, analytics, external script, or runtime dependency.
- The current session's conversations are held in browser memory and are cleared when the page is refreshed or closed.
- Theme and starred-chat preferences are stored locally in browser localStorage. The app does not save message contents there.
- This is a text-export reader. It does not reconstruct original Instagram photos, videos, voice notes, reactions, or other binary attachments unless the export represents them as text.
- This is a viewer, not a messaging client. Sending or replying to messages is intentionally disabled.
- Parsed/exported timestamps are normalized when exporting; the exported text does not preserve the exact original timezone notation.

## Project structure

```text
instagram-dm-viewer/
├── index.html   # Complete application: HTML, CSS, and JavaScript
└── README.md    # Documentation
```

## License

No license has been added. Unless a license file is included, standard copyright rules apply and reuse is not automatically granted.
