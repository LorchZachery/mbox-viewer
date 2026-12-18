# What export.py writes

All outputs go in the `-o` folder. `--only html,csv,threads,attachments,pdf` picks parts (default: everything but pdf; `--pdf` adds PDFs).

## index.html: the email viewer

One self-contained page: open it by double-clicking, in any browser, offline. No server, nothing to install, no data leaves the computer.

- Left: filters for emails with attachments, Gmail labels (or folder labels), years and top senders, with counts.
- Middle: the matching emails, newest first (switch to oldest first), with sender, date, subject, a snippet and a paperclip for attachments.
- Right: the email, with From/To/Cc/Date, labels, attachment links (open the saved files), earlier/later in the conversation, and a link to the printable conversation.
- Search box: plain words (all must appear), `"exact phrase"`, `-word` to exclude, `from:anna`, `to:sam`, `subject:invoice`, `label:receipts`, `has:attachment`, `after:2021-01-01`, `before:2022-01-01`. Searches subject, people, attachment names and text.
- Keys: `/` to search, `j`/`k` to move through the list. `index.html#q=words` opens with a search, `index.html#m=123` opens email 123.

Safety: email HTML is converted to text; scripts, styles, tracking pixels and remote images are never loaded. The page has a Content-Security-Policy that blocks all network requests. Links in emails open in a new tab only when clicked.

Size: about the size of the archive's text. Browsers stay comfortable up to a few hundred MB; for bigger archives use a date range or label, or `--no-bodies`. Text longer than `--body-limit` (default 100,000 characters) is cut in the viewer only.

## messages.csv

One row per email, sorted by date, UTF-8 with a byte-order mark so Excel shows accents correctly. Columns:

`number, date, utc_offset, date_utc, from_name, from_email, to, cc, subject, labels, thread, attachment_count, attachments, size_bytes, message_id, source_file, body`

- `date` is `YYYY-MM-DD HH:MM:SS` in each email's own time zone (or `--tz`), which Excel and Sheets recognize as a date; `utc_offset` is that zone's offset (`UTC-07:00`); `date_utc` is ISO 8601 UTC.
- `source_file` is the input file the email came from (useful when combining several).
- Lists (to, cc, labels, attachments) are joined with "; ".
- `thread` groups a conversation (same id = same conversation).
- `body` is cut at 32,000 characters (Excel's cell limit is 32,767); the report counts cut rows. `--no-bodies` leaves the column out.
- Cells starting with `=`, `+`, `-` or `@` get a leading `'` so a spreadsheet won't run them as formulas (a known attack through CSV files). `--no-formula-guard` turns that off.

## threads/: print-ready pages

One HTML page per conversation (default), per email (`--print-mode message`) or one page for everything (`--print-mode single`). Clean print layout: headers, attachment list with links, quoted lines in gray. Open one and Print > Save as PDF for a perfect PDF in any language.

## attachments/

Each email's files in `attachments/NUMBER_DATE_subject/`, with original names (made safe for Windows and Mac; duplicates become `name (2).ext`). Forwarded emails are saved as `.eml`, calendar invites as `.ics`. `attachments/index.csv` lists every file with its email's number, date, sender and subject.

Small inline images (logos, signature images, spacers under 100 KB shown inside the HTML) are skipped by default and counted; `--include-inline` saves them. Inline PDFs, documents and full-size photos always count as attachments. `--type pdf,jpg` and `--min-size BYTES` narrow what is saved.

## pdf/: PDFs

`--pdf` writes one PDF per printable page (same `--print-mode`).

- **Browser engine** (default when Chrome, Edge, Chromium or Brave is installed): prints the HTML pages with the browser in headless mode. Every language and emoji prints correctly. About a second per PDF, so for thousands of conversations narrow with filters or use `--print-mode single`. Set `MBOX_VIEWER_BROWSER=/path/to/browser` if it isn't found.
- **Built-in engine** (`--pdf-engine builtin`, or when no browser is found): pure Python, fast, works anywhere. Uses the standard PDF Helvetica font, so it covers English and Western European text; other scripts (Chinese, Arabic, Cyrillic...) and emoji print as `?` and the report counts them.
- `--embed-attachments` always uses the built-in engine (a browser can't embed files; the report says so) and puts each email's attachments inside the PDF; open them from the PDF viewer's attachments panel (Adobe Acrobat, Preview's sidebar, Chrome and Firefox list them too).
- `--page a4` for A4 paper (built-in engine; the browser engine uses the system default).

## search.py

Lists matches (`--max`, default 50) with number, date, sender, subject and a snippet. `--show NUMBER` prints an email in full (text cut at `--limit` characters, default 20,000), `--thread NUMBER` prints its whole conversation, `--count-by sender|domain|year|month|label|recipient` counts.
