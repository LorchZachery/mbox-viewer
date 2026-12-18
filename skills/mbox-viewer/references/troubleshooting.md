# Troubleshooting

## The archive is huge (several GB)

The scripts read one email at a time, so size is not a problem for `info.py` and `search.py`. `export.py` keeps the text of the exported emails in memory to build conversations: about the size of the text, not of the attachments. For tens of GB or 100,000+ emails, export a year or a label at a time (`--after`, `--before`, `--label`) into separate folders, or build the viewer with `--no-bodies`. Attachments are written to disk as they are read.

## Google Takeout came in several zip files

Each part is a separate zip. Pass all the parts, or the folder they're in: every part that holds a mailbox is read. If the scripts find no mbox in the parts, or the mailbox looks cut short (far fewer emails than expected, the last one incomplete), request the Takeout again with the largest file size (50 GB) so the whole mailbox lands in one file.

## "This doesn't look like an mbox or .eml file"

The file doesn't start with a `From ` line or email headers. Common causes: it's a zip with another extension, a .pst/.olm from Outlook (see `getting-your-mail.md`), an incomplete download, or an index file (`.msf`, `Info.plist`, `table_of_contents`). Apple Mail exports: pass the `Name.mbox` folder, not a file inside it other than `mbox`.

## Strange characters (Ã©, �, ?)

- In the viewer, CSV or HTML pages: the email declared the wrong character set. The scripts try the declared set, then UTF-8, then Windows-1252, and count the fallbacks in the report. A few odd characters in those emails are expected.
- In built-in PDFs: `?` stands for characters the built-in font can't draw (non-Western scripts, emoji). Use the browser engine or print the `threads/` page from a browser.
- In Excel: open `messages.csv` by double-clicking (it has a UTF-8 marker). If an old Excel still garbles it, use Data > From Text/CSV and pick UTF-8.

## Dates are missing or wrong

Each email's `Date` header is used; if it is missing or unreadable, the date from the mbox `From ` line, then the newest `Received` header. Emails with no date at all sort last and are left out by `--after`/`--before`. `info.py` and the CSV `date` column show each email's own time zone; use `--tz Area/City` to see everything in one zone.

## The same email appears twice

Combining overlapping exports (two Takeouts, or Inbox plus All Mail) repeats emails. `info.py` counts repeated Message-IDs; add `--dedupe` to any script to keep the first copy. A single Gmail Takeout has each email once even if it has several labels.

## Conversations are split or merged wrongly

Gmail Takeout records Gmail's own conversation id, which is used as is. Other mail is grouped by `References`/`In-Reply-To` headers, and a reply ("Re:") with no such headers joins the latest earlier email with the same subject. Emails that share only a subject without "Re:" stay separate.

## What the warnings mean

| Warning | Meaning |
|---|---|
| Includes Spam (N) and Trash (N) | Gmail Takeout always includes them; filter with `--exclude-label`. |
| N message(s) could not be read | A damaged message; it is skipped and numbered so the rest still work. |
| inline image(s) not saved | Logos and signature images; `--include-inline` saves them. |
| cut to 32,000 characters in the CSV | Excel's cell limit; the viewer and printable pages have the full text. |
| printed as '?' in the built-in PDFs | Characters outside Western European text; use a browser for PDFs. |
| index.html is over 300 MB | Browsers get slow; export by date range or label, or `--no-bodies`. |
