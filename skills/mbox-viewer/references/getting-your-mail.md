# Getting your mail as an mbox file

Menu names change; if a step doesn't match, the provider's help page has the current wording.

## Gmail and Google Workspace (Google Takeout)

1. Go to takeout.google.com, signed in to the account.
2. Click **Deselect all**, then tick **Mail**. To export only some labels, use **All Mail data included** and pick labels.
3. **Next step**: choose delivery (download link by email is simplest), **Export once**, file type **.zip** (or .tgz) and a file size. Large mailboxes are split into several files of that size.
4. Google emails a link when the export is ready: minutes for small mailboxes, hours or a day or more for large ones. Links expire after about a week.
5. The mail is in `Takeout/Mail/All mail Including Spam and Trash.mbox`. You don't need to unzip it: pass the .zip (or .tgz) to the scripts. If the export was split, the mbox is inside one of the parts; pass them all or the folder they're in.

Gmail labels are kept in each email (the `X-Gmail-Labels` header): the viewer, CSV and `--label` filters use them. An email with several labels appears once, with all its labels. Spam and Trash are always included; leave them out with `--exclude-label Spam --exclude-label Trash`.

Workspace accounts: an admin can turn Takeout off. Ask the admin, or use Thunderbird (below) with IMAP.

## Apple Mail (Mac)

Select a mailbox in the sidebar, then **Mailbox > Export Mailbox...** and choose a folder. Mail writes a folder called `Name.mbox` containing a file named `mbox`. Pass the `Name.mbox` folder (or a folder of several) to the scripts.

## Thunderbird (Windows, Mac, Linux)

Thunderbird stores each folder as an mbox file with no extension (`Inbox`, `Sent`, ...) in its profile, under `Mail/` or `ImapMail/`. Find the profile from **Help > Troubleshooting Information > Profile Folder > Open Folder**. Pass a folder file or the whole account folder (the `.msf` index files are ignored).

Or install the **ImportExportTools NG** add-on: right-click a folder > ImportExportTools NG > Export folder (mbox).

## Outlook, Yahoo, iCloud, AOL, Proton and others

Outlook exports .pst (Windows) or .olm (Mac), not mbox. These providers have no direct mbox export. The reliable free route:

1. Add the account to Thunderbird (or Apple Mail on a Mac) with IMAP and let it download every folder. Proton needs the Proton Mail Bridge app for IMAP.
2. Export the folders as mbox (Thunderbird: ImportExportTools NG; Apple Mail: Export Mailbox).

Existing .pst files: Thunderbird on Windows can import them from a local Outlook install (Tools > Import), after which they are mbox files in the profile.

## Single emails (.eml)

Most mail apps save one email as `.eml` (drag it to the desktop, or File > Save As). The scripts read .eml files and folders of them like an mbox.

## Putting an mbox back into a mail app

- **Thunderbird**: ImportExportTools NG > Import mbox file.
- **Apple Mail**: File > Import Mailboxes > Files in mbox format.
- **Gmail**: there is no mbox import. Import into Thunderbird or Apple Mail with the Gmail account added over IMAP, then drag the messages into a Gmail folder.
