<p align="center">
  <img src="assets/header.png" alt="Vaultenium" width="100%">
</p>

<h3 align="center">Notes, flashcards and review — in one window. On your own computer.</h3>

<p align="center">
  <a href="../../releases"><b>Download for Windows</b></a> ·
  <a href="https://vaultenium.com">vaultenium.com</a> · alpha 0.1.0
</p>

<p align="center">
  <a href="README.ru.md">Русский</a> · <b>English</b>
</p>

**Vaultenium is a platform for learning on your own terms.** You write notes, the
app turns them into flashcards and quizzes you on a schedule — until the material
sticks. No sign-up, no cloud, no internet required: everything lives on your
computer as ordinary files.

---

## Why it matters

Studying usually falls apart into three unconnected pieces: notes in one app,
flashcards in another, and the review schedule in your head. You end up typing
the same material twice — and still forget what you already learned.

Vaultenium keeps it all in one place: **the note is the source, the flashcard is
the digest, and the schedule decides what to ask you today**. Select a phrase in
a note and you get a flashcard. The card remembers where it came from, so edits
to the note show up right next to it.

## What you get

**Notes you actually want to live in.** A live editor: headings, lists, tables,
code, images and diagrams are rendered as you type, with no preview pane. Images
come from the clipboard, a file or a screenshot and are stored inside the vault
folder. Diagrams are drawn in a separate window — canvas, shapes, connectors,
zoom — and show up in both the note and the flashcard. There is also
search across the whole vault, pinned notes, tabs, split screen and themes.

**Flashcards made from your notes.** Four formats: question and answer, long
answer, word–translation pairs, and cloze text. Tired of inventing questions?
Select the text and get a card from the selection. Cards are edited in a separate
window with highlighting and tags.

**Review that doesn't let you forget.** The schedule brings a card back exactly
when you are about to forget it. You answer by typing — the app checks you, not
the other way round. History, statistics and today's queue show what is solid and
what is slipping. A built-in course, «How to start», gets you to your first note
and first flashcard in three steps.

**Your data is yours.** A vault is just a folder on disk: notes are files you can
see in Explorer and put into cloud sync or on a flash drive. You can keep several
vaults, move them, back them up and restore them. And one writer per folder: if a
vault is already open in another window, the app tells you instead of silently
overwriting your data.

**Updates on your terms.** The app quietly checks whether a new version exists
and then waits: when the **Update** button appears, you decide whether to download
now or later. Nothing is downloaded or installed without your click.

## Download

Every version lives in **[Releases](../../releases)**. Each release contains:

| File | Purpose |
|---|---|
| `Vaultenium-0.1.0-setup.exe` | Installer for Windows 10 and 11, 64-bit: Start menu shortcut, uninstall via «Programs and Features» |
| `SHA256SUMS.txt` | Checksum — to make sure the file downloaded completely |

There is a single build: no portable variant. macOS and Linux are not built yet.

## First launch

1. **Windows will warn about an unknown publisher** (SmartScreen). That is
   expected: the build is not signed with a paid certificate. Click «More info» →
   «Run anyway».
2. **The app asks you to choose a vault folder.** It is an ordinary folder on
   disk: notes are stored there as files, flashcards in a database inside it. You
   can point it at a cloud-synced folder to keep a copy.
3. **Then «How to start»**: three steps, enough to create your first note and your
   first flashcards.

## Where everything lives

- **Vault** — the folder you picked: notes as files, flashcards in a database inside it.
- **Settings** — `%APPDATA%\Vaultenium`.
- **Vault backup** — settings → «Vaults» → «Save a copy…»: the app copies the whole
  folder, database included.

You can verify the downloaded file in PowerShell:

```powershell
Get-FileHash .\Vaultenium-0.1.0-setup.exe -Algorithm SHA256
```

The resulting string must match the one in `SHA256SUMS.txt`.

## What's next

**A mobile app is in development right now**: the same notes and review close at
hand, not only at the computer. Device sync comes with it.

## Honest notes on the alpha

This is an early version: the core already works every day, but not everything is
polished. What we know:

- Windows-only build;
- the installer is unsigned — hence the SmartScreen warning;
- some service messages still go to the log instead of the screen.

Send bugs and wishes to **support@vaultenium.com** — there is a **«Report a
problem»** item in settings: it collects the logs and sends them to support so
you don't have to hunt for anything by hand.

## Contact

- Support email: **support@vaultenium.com**
- Website: **https://vaultenium.com**

Thanks for trying it. At this stage your feedback shapes the product more than
anything else: tell us what was unclear, what is missing and what broke.
