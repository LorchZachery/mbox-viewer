---
name: mbox-viewer
description: "Email archive viewer and converter that runs tested scripts on real .mbox files instead of guessing. Use it when someone has an .mbox file (Gmail Google Takeout export, Thunderbird, Apple Mail, Yahoo or any mail export) or .eml files and wants to open, view, read, search or browse old emails, convert MBOX to PDF, MBOX to CSV or Excel, print emails or a whole conversation, extract attachments from an mbox, find a specific email in an archive, or count emails by sender, year or label. Turns the archive into a searchable offline email viewer (one HTML page, no upload, no install), a spreadsheet with one row per email, print-ready conversation pages, PDFs (with attachments embedded if asked) and a folder of every attachment. Reads Takeout .zip and .tgz without unpacking, Apple Mail .mbox folders, Thunderbird mailbox files and Gmail labels. Handles big archives, odd character sets, missing dates and duplicate copies, and reports every message read, skipped or cut."
license: MIT
compatibility: Python 3.9+ standard library. Works offline; no account, no upload. PDFs use Chrome, Edge or Chromium if installed, else a built-in writer.
metadata:
  author: Lorch Labs LLC
  version: "1.1.0"
---

# MBOX Viewer

Open, search and convert email archives (.mbox, .eml, Google Takeout .zip/.tgz) with deterministic scripts. Archives hold thousands of emails and are often gigabytes: **never read an mbox into the chat or hand-write a CSV, PDF or HTML page of emails**. Run the scripts, then report what they printed.

## Ground rules (always)

- **Inspect first.** Run `info.py` on the input. It counts emails, conversations and attachments, lists senders, years and Gmail labels, and finds problems (Spam and Trash included, duplicate copies, emails with no date, unreadable messages).
- **Never change the user's archive.** Scripts only read it and write into a new output folder (`-o`). `export.py` refuses a folder that already has files unless `--overwrite`.
- **Report every count and warning** the scripts print: emails read and exported, attachments saved, inline images skipped, text cut, characters a PDF couldn't draw. Never summarize a warning away.
- **Email is private.** Work on the files locally. Quote only what the user asked about; don't paste whole emails or lists of addresses into the chat unless asked. The outputs never load remote images or run scripts from emails.
- **Ask before leaving things out.** Gmail Takeout includes Spam and Trash; say so and offer `--exclude-label Spam --exclude-label Trash` rather than dropping them silently.

## Running the scripts

Scripts are in `scripts/` next to this file and need only Python 3.9+. Paths are relative to this skill's folder, for example `python3 scripts/info.py ~/Downloads/takeout.zip`. Every script has `--help`, prints a markdown report by default and JSON with `--json`. Exit code 0 is success; 1 is bad input (the message says why); 2 is a mistyped option (argparse prints usage). On Windows, use `py` (or `python`) if `python3` isn't found.

**The user didn't say where the file is?** Don't ask for a path. Run `info.py` with no file (or `find_files.py`, with a folder to look in another place): it lists the likely files in Downloads, Desktop and Documents, newest first, with the next command. Name the one you are about to use, so the user can say if it's the wrong one. It reads only file names and the names inside zips.

Inputs: `.mbox` files, mailbox files with no extension (Thunderbird), Apple Mail `Name.mbox` folders, `.eml` files, Google Takeout `.zip`/`.tgz` (read in place), `.mbox.gz`, or a folder (every mailbox inside). Several inputs can be combined (the CSV's `source_file` column says which file each email came from); add `--dedupe` to skip repeated copies of the same email. Mailing-list archives that write addresses as `user at example.org` are read as `user@example.org`. Outlook `.pst`/`.olm` are not mbox: say how to convert them (`references/getting-your-mail.md`).

Every email has a **number**: its position in the archive, the same in every script and run. Use it to point at emails.

## Which script for which request

| The user says | Run |
|---|---|
| "What's in this mbox?", "how many emails", "open this mbox file" | `info.py FILE` |
| "View / read / browse my Gmail Takeout", "mbox viewer", "make it searchable" | `export.py FILE -o mail-export` then open `mail-export/index.html` |
| "MBOX to CSV", "mbox to Excel", "list every email in a spreadsheet" | `export.py FILE -o out --only csv` |
| "Convert mbox to PDF", "print these emails" | `export.py FILE -o out --only pdf` (one PDF per conversation); per email: `--print-mode message`; one PDF: `--print-mode single`. Drop `--only pdf` for `--pdf` to get the viewer and CSV too |
| "PDF with the attachments" | add `--embed-attachments` (uses the built-in PDF writer, which embeds each email's files; add `--include-inline` to embed small inline images too) |
| "Extract / save all attachments", "just the PDFs" | `export.py FILE -o out --only attachments` (`--type pdf,docx`, `--min-size 50000`, `--include-inline`) |
| "Find the email from X about Y", "when did Z send..." | `search.py FILE --from X --search "Y"`, then `search.py FILE --show NUMBER` |
| "Show me the whole conversation" | `search.py FILE --thread NUMBER` |
| "Who emails me most", "emails per year", "which labels" | `search.py FILE --count-by sender` (or `domain`, `year`, `month`, `label`, `recipient`) |
| "Only 2019", "only the Receipts label", "without spam" | add filters: `--after 2019-01-01 --before 2020-01-01`, `--label Receipts`, `--exclude-label Spam` |

Filters work in all three scripts: `--after`, `--before` (YYYY-MM-DD), `--from`, `--to`, `--subject`, `--label`, `--exclude-label`, `--has-attachment`, `--search "words or \"exact phrase\""`, `--dedupe`.

## Workflow

1. **Inspect**: `python3 scripts/info.py INPUT`. Read "Issues found" and "Suggested next steps". If the user doesn't have an mbox yet, give the export steps from `references/getting-your-mail.md`.
2. **Ask only what changes the result**: leave out Spam/Trash? A date range or label (for very large archives)? PDFs one per conversation, per email or one file? Their time zone if they care about exact times (`--tz America/Chicago`).
3. **Run** `export.py` for files, `search.py` for questions. For a question ("when did the airline email me?"), search first and answer from `--show`; only export when they want files.
4. **Report** in this shape:

```markdown
**Done:** <what was made, where>

| | Count |
|---|---|
| Emails read | ... |
| Emails exported | ... |
| Conversations | ... |
| Attachments saved | ... |

- <each file or folder made, one line each>
- <each warning, in plain words>

Open: `<path to index.html>`
Next: <one line, e.g. how to print a conversation to PDF or open the CSV in Excel>
```

5. Tell the user how to open what was made: double-click `index.html` (any browser, offline; search box takes `from:`, `to:`, `label:`, `has:attachment`, `after:`, `before:`, quotes and `-word`); open `messages.csv` in Excel/Numbers/Sheets; open a page in `threads/` and use Print > Save as PDF for a perfect PDF of any conversation.

No code execution available? Explain what the scripts would do and point the user to the repository; don't try to parse an mbox in the chat.

## References

- `references/getting-your-mail.md`: exporting mail to mbox from Gmail (Google Takeout), Apple Mail, Thunderbird, Outlook, Yahoo, iCloud and others; importing mbox back into a mail app.
- `references/outputs.md`: what each output holds, CSV columns, viewer search syntax, PDF engines and their limits, privacy and safety of the outputs.
- `references/troubleshooting.md`: huge archives, split Takeout downloads, garbled characters, missing dates, duplicates, Outlook files, what each warning means.
