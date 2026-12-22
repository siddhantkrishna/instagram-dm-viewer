# Instagram DM Viewer

A lightweight, privacy-first viewer for exported Instagram direct-message conversations. Load one or many chat `.txt` files and read them in an Instagram-inspired inbox and conversation interface — directly in your browser.

**No backend. No uploads. No external dependencies.**

## Features

- **Multiple chat files:** Select multiple `.txt` files, choose an entire folder, or drag and drop files/folders into the page.
- **Inbox sidebar:** Browse loaded conversations, search by filename or username, and see a message-count preview.
- **Instagram-inspired chat UI:** Dark mode by default, with a light-mode toggle.
- **Participant control:** Choose which participant represents “Me” to place your messages on the right; use **Swap sides** to switch quickly.
- **In-chat search:** Search message text, highlight matches, and navigate through matches with Previous/Next (or Enter / Shift+Enter while focused in the search field).
- **Readable conversations:** Date dividers, grouped consecutive messages, timestamps, multiline text, and emoji support.
- **Navigation:** Jump to the top or bottom of the current conversation.
- **Local processing:** Files are read using the browser's FileReader API. Chat contents are not sent to a server.

## Run locally

1. Open the repository and download the [`index.html`](./index.html) file (or clone the repository).
2. Open `index.html` in a modern browser such as Chrome, Brave, Safari, or Edge.
3. Use **Upload chats** to choose TXT files, or **Folder** to load a folder of exported conversations.
4. Select a conversation in the sidebar. Choose your participant in the **Me** selector if the automatic selection is incorrect.

You can also drag and drop TXT files or a folder onto the page.

## Publish with GitHub Pages

This is a static, single-file application and does not require a build step.

1. In the repository, open **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select branch **main** and folder **/(root)**, then save.
4. After GitHub Pages finishes publishing, open the URL shown in the Pages settings. For this repository, the expected project URL is:

   `https://siddhantkrishna.github.io/instagram-dm-viewer/`

GitHub Pages must be enabled in repository settings before that URL will serve the application.

## Supported text structure

The parser recognizes common timestamp-and-sender layouts, including examples such as:

```text
[2026-12-21 16:40:00] Alex: Hey!
2026-12-21 16:41:00 - You: Hello
21/12/2026, 16:42 - Alex: How are you?
Dec 21, 2026, 4:43 PM - You: Good!
```

A new timestamp/sender line starts a new message. Lines that do not match a supported message header are appended to the previous message so multiline messages are retained. If an unrecognized line appears before any parsed message, it is shown as a system message rather than discarded.

Export formats can vary by Instagram version, locale, and export settings. If a particular TXT format is not recognized correctly, adjust the parsing expressions in the `detect()` and `parseDate()` functions in `index.html` for that format.

## Privacy and limitations

- All chat parsing and rendering happen in the browser tab that you opened.
- The application does not contain a backend, analytics, remote storage, or upload feature.
- The light/dark preference may be saved in your browser's localStorage. Conversation contents are not saved by the application.
- Keep exported chat files private and use a trusted device/browser. Closing or refreshing the page clears the loaded conversations.
- This viewer displays text exports. It does not reconstruct Instagram's original media, voice notes, reactions, or other attachments unless those are represented as text in the export.
- The parser is designed for common text-export patterns, not every possible Instagram export variation.

## Project structure

```text
instagram-dm-viewer/
└── index.html
```

The application is intentionally kept in one file: HTML, CSS, and JavaScript are embedded in `index.html`.

## License

No license has been specified yet. Until a license is added, standard copyright restrictions apply; do not assume the code is available for unrestricted reuse.
