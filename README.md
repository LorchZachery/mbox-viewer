# MBOX Viewer: Open MBOX Files, Convert MBOX to PDF and CSV, View Gmail Takeout Email Offline

An open-source **AI agent skill** that opens, searches and converts email archives. Give your AI assistant the `.mbox` file from a Gmail Google Takeout export, Thunderbird, Apple Mail or any other mail app and ask in plain words: let me read these old emails, convert this mbox to PDF, put every email in a spreadsheet, save all the attachments, find the email from the airline in 2019.

A chat assistant can't open a 5 GB mailbox, and pasting your email into a chat isn't a good idea anyway. This skill gives it **tested Python scripts** that run on your computer, read the real archive one email at a time and report exactly what happened: emails read and exported, conversations, attachments saved, and anything left out.

Works with **Claude Code, Claude.ai, ChatGPT, OpenAI Codex, Cursor, GitHub Copilot, Gemini CLI** and any agent that supports the open [Agent Skills](https://agentskills.io) format. The scripts are plain Python 3.9+ with no dependencies, and work offline.

**Guide and FAQ:** [lorchlabs.com/skills/mbox-viewer](https://lorchlabs.com/skills/mbox-viewer)

## What you get

One command (`export.py takeout.zip -o my-email`) makes a folder with:

- **`index.html`: a searchable email viewer.** Double-click it: it opens in any browser, offline, with no server and nothing to install. Search like Gmail (`from:`, `to:`, `label:`, `has:attachment`, `after:`, `before:`, `"exact phrase"`), filter by label, year or sender, read whole conversations, open attachments.
- **`messages.csv`: one row per email** (date, from, to, cc, subject, Gmail labels, attachments, text) for Excel, Numbers or Google Sheets.
- **`threads/`: print-ready conversations.** Open one and Print > Save as PDF.
- **`attachments/`: every attachment**, in a folder per email with its original name, plus an index.
- **`pdf/`** (with `--pdf`): a PDF per conversation, per email, or one PDF for everything, optionally with the attachments embedded in the PDF.

## Questions it answers

### How do I open an MBOX file?
An .mbox file is a mailbox: many emails stored in one text file. Mail apps can import it, but you don't need one: `export.py Inbox.mbox -o my-email` turns it into `my-email/index.html`, a free **mbox viewer** that opens in Chrome, Safari, Edge or Firefox on Mac, Windows or Linux. It reads Gmail Takeout, Thunderbird, Apple Mail and other mbox files, and `.eml` files.

### How do I view my Gmail Takeout email?
Google Takeout gives you `All mail Including Spam and Trash.mbox` inside a zip. Pass the zip as it is: `export.py takeout-001.zip -o gmail`. The viewer keeps your Gmail labels (Inbox, Sent, Important, your own labels) as filters. Takeout always includes Spam and Trash; add `--exclude-label Spam --exclude-label Trash` to leave them out.

### How do I convert MBOX to PDF?
`export.py Inbox.mbox -o out --pdf` writes one PDF per conversation. `--print-mode message` makes one PDF per email, `--print-mode single` one PDF with everything. If Chrome, Edge or Chromium is installed it prints through the browser, so every language and emoji comes out right; otherwise a built-in PDF writer handles English and Western European text. Narrow it first with filters such as `--from bank.com --after 2023-01-01`.

### How do I convert MBOX to PDF with attachments?
Add `--embed-attachments`: each email's files (PDFs, photos, documents) are embedded inside its PDF and open from the PDF viewer's attachments panel. The attachments are also saved as normal files in `attachments/`.

### How do I convert MBOX to CSV or Excel?
`export.py Inbox.mbox -o out --only csv` writes `messages.csv` with one row per email: date (in the email's time zone and in UTC), sender name and address, recipients, subject, labels, conversation id, attachment names and the text. It's UTF-8 so accents show correctly in Excel, long emails are cut at Excel's cell limit (and counted), and cells that look like spreadsheet formulas are neutralized.

### How do I extract attachments from an MBOX file?
`export.py Inbox.mbox -o out --only attachments` saves every attachment with its original file name, one folder per email, plus `attachments/index.csv` listing which email each came from. `--type pdf,jpg` keeps only those types; `--min-size 50000` skips small files; logos and signature images are skipped unless you add `--include-inline`.

### How do I search an MBOX file?
Open the viewer and type in the search box, or ask your assistant: it runs `search.py Inbox.mbox --from airline --search "booking confirmation"`, lists the matches and reads the one you want with `--show NUMBER`, or the whole conversation with `--thread NUMBER`. `--count-by sender` (or `domain`, `year`, `month`, `label`) answers "who emails me most" and "how many emails per year".

### Can I open an MBOX file in Outlook or Gmail?
Not directly: Outlook uses .pst files and Gmail has no mbox import. Thunderbird and Apple Mail can import mbox files. To just read and search an archive, the viewer here needs no mail app at all.

### Is there a free way to convert MBOX to PDF without an online converter?
Yes. Most "convert MBOX to PDF online free" and "MBOX to Excel converter online" sites ask you to upload your whole mailbox. This skill is free and open source and runs on your own computer, so the email never leaves it.

### Is it safe? Does my email get uploaded?
No upload. The scripts run on your computer (or in your AI tool's sandbox) and make no network requests. The viewer shows email as text: it never runs scripts from emails or loads remote images and tracking pixels, and its security policy blocks every network request.

A free **mbox viewer**, **MBOX to PDF converter**, **MBOX to CSV converter** and **attachment extractor** your AI assistant can run, with no upload.

## Example output

`info.py "All mail Including Spam and Trash.mbox"`:

```text
## Email archive: 8 message(s)

| Type                    | Gmail (Takeout)          |
| Messages                | 8                        |
| Conversations (threads) | 6                        |
| Date range              | 2024-01-15 to 2024-07-01 |
| Attachments             | 7 (584 bytes), plus 1 inline images |

**Gmail labels:** Inbox (4), Opened (3), Important (1), Sent (1), Spam (1), Trash (1)
**Your labels:** Trips, 2024 (2)

### Issues found
- The export includes Spam (1) and Trash (1). Gmail Takeout always includes them.
```

## Install

### Claude Code

```text
/plugin marketplace add LorchZachery/mbox-viewer
/plugin install mbox-viewer@mbox-viewer
```

### Codex, Cursor, GitHub Copilot, Gemini CLI and other agents

```bash
npx skills add LorchZachery/mbox-viewer
```

This uses the open-source [`skills`](https://github.com/vercel-labs/skills) installer (needs Node.js) and asks which agents to install for.

### Claude.ai and the Claude desktop app

1. Download `mbox-viewer.zip` from this repo's [Releases](https://github.com/LorchZachery/mbox-viewer/releases) page.
2. In Claude, open **Customize > Skills** (on some plans and versions this is under **Settings**), choose **Add**, then **Upload skill**, and select the zip.
3. Turn the skill on. Skills need code execution enabled; on Team and Enterprise plans an admin may need to allow uploads.

### ChatGPT

1. Download `mbox-viewer.zip` from [Releases](https://github.com/LorchZachery/mbox-viewer/releases).
2. In ChatGPT, open **Skills** (at the time of writing: **Plugins** in the sidebar, then the **Skills** tab), choose **Add**, then **Upload from your computer**.
3. Skills in ChatGPT are currently available on Business, Enterprise, Healthcare and Edu workspaces, and a workspace admin may need to enable skill uploads. Menu names change; check OpenAI's help center if yours differ.

Cloud chat apps have upload size limits, so for a multi-gigabyte mailbox use a local agent (Claude Code, Codex, Cursor, Gemini CLI) or run the scripts yourself.

### Remote MCP server: ChatGPT, Claude and other apps, nothing to install

The same scripts also run as a free remote MCP server. No account, no sign-in:

```text
https://mbox-mcp.lorchlabs.com/mcp
```

- **ChatGPT**: open **Plugins**, choose **+**, then **Add custom MCP server**, paste the URL and pick **No authentication**.
- **Claude**: **Customize > Connectors > Add custom connector**, paste the URL, choose **No sign-in**.
- **Claude Code**: `claude mcp add --transport http mbox-viewer https://mbox-mcp.lorchlabs.com/mcp`
- **Codex**: `codex mcp add mbox-viewer --url https://mbox-mcp.lorchlabs.com/mcp`

Files are processed in memory and deleted when the tool finishes. Setup for VS Code, Cursor and other clients: [lorchlabs.com/mcp](https://lorchlabs.com/mcp).

### Manual install

Copy the `skills/mbox-viewer` folder into your agent's skills folder (for example `~/.claude/skills/` for Claude Code).

## How to use it

Point to your file and just ask, for example:

- "I downloaded my Gmail with Google Takeout. Make it something I can read and search."
- "Convert this mbox to PDF, one file per conversation."
- "Put all my emails from 2022 in a spreadsheet."
- "Save every PDF attachment from my old work mailbox."
- "Find the email from the landlord about the deposit."
- "Who sent me the most email last year?"

## The scripts

All in `skills/mbox-viewer/scripts/`, Python 3.9+ standard library only, each with `--help`, a markdown report by default and `--json`:

| Script | What it does |
|---|---|
| `info.py` | Inspect an archive: emails, conversations, date range, senders, Gmail labels, attachments, problems; suggests next steps |
| `export.py` | Make the offline viewer, the CSV, print-ready conversations, PDFs and the attachments folder |
| `search.py` | Search, read one email or a whole conversation, count by sender, domain, year, month or label |

Inputs: `.mbox` files, Thunderbird mailbox files, Apple Mail `.mbox` folders, `.eml` files, Google Takeout `.zip`/`.tgz` (read without unzipping) or a folder of any of these. Filters in every script: `--after`, `--before`, `--from`, `--to`, `--subject`, `--label`, `--exclude-label`, `--has-attachment`, `--search`, `--dedupe`.

The archive is only read, never changed, and `export.py` won't write into a folder that already has files unless you pass `--overwrite`.

Run the tests with `python3 -m pytest -q tests` (or `python3 -m unittest discover -s tests`). They cover Gmail Takeout, Thunderbird, Apple Mail and .eml input, zipped and tarred Takeouts, mboxrd and unescaped `From ` lines, CRLF files, encoded headers, quoted-printable and base64 bodies, wrong and East Asian character sets, HTML-only email, inline images, forwarded emails, calendar invites, unsafe attachment names, script injection, PDFs and a 5,000-email archive. All test emails are made up.

## FAQ

**How big an archive can it handle?**
It reads one email at a time, so `info.py` and `search.py` handle any size. The viewer is comfortable up to a few hundred MB of text; for very large mailboxes, export a year or a label at a time.

**Does it show the email's original formatting?**
It shows the text of every email, with links, lists and quotes kept, and converts HTML-only emails to text. That is what makes it safe to open offline and what prints cleanly; images inside emails are not shown (image attachments are saved).

**Does it keep Gmail labels?**
Yes. Labels are filters in the viewer, a column in the CSV and a `--label` option.

**What about .pst or .olm files from Outlook?**
Those aren't mbox. The guide in `references/getting-your-mail.md` shows how to get mbox files from Outlook, Yahoo, iCloud and other providers through Thunderbird or Apple Mail.

**Does it change my mbox file?**
No. Everything is written to a new output folder.

## License

[MIT](LICENSE)

More free skills from Lorch Labs: [Wrapped for any app](https://github.com/LorchZachery/wrapped-anything) · [Spotify all-time stats](https://github.com/LorchZachery/spotify-all-time-stats) · [Photo date fixer (Google Takeout photo dates)](https://github.com/LorchZachery/photo-date-fixer) · [VCF contacts converter (CSV to VCF, merge duplicates)](https://github.com/LorchZachery/vcf-contacts-converter) · [GPX file fixer (merge, convert, reduce points)](https://github.com/LorchZachery/gpx-file-fixer) · [Printable topo map (GPX to PDF map)](https://github.com/LorchZachery/printable-topo-map) · [Backcountry trip planner (hiking time calculator)](https://github.com/LorchZachery/backcountry-trip-planner) · [App store age verification (Texas SB 2420, California AB 1043)](https://github.com/LorchZachery/app-store-age-verification) · [App business review (legal review and launch checklist)](https://github.com/LorchZachery/app-business-review) · [Android developer verification (package name and signing key)](https://github.com/LorchZachery/android-developer-verification)

<sub>Made by Lorch Labs LLC · [lorchlabs.com](https://lorchlabs.com) · [admin@lorchlabs.com](mailto:admin@lorchlabs.com)</sub>
