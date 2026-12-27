# Archivist Prime eReader

A calm, Kobo-style e-book reader for Windows, made for our book club. Turn pages with a Bluetooth page turner,
skip between chapters, and (if you like) let your reading update your shelf in the Archivist Prime Discord bot
and on Hardcover by itself.

**[Download the latest version](https://github.com/tsckaay/Archivist-Prime-eReader/releases/latest)**: under
*Assets*, click `Archivist-Prime-eReader-Setup-….exe`.

## Installing

1. Download the `Setup` file above and open it.
2. Windows may show a blue box saying **"Windows protected your PC"**. That's because the app is new and not
   from a big company. Click **More info**, then **Run anyway**. You only see this once.
3. It installs by itself (no questions, no admin password) and opens. There's a shortcut on your desktop and in
   the Start menu.

**Updates are automatic.** The app checks for new versions while it's open. When one is ready, a bar at the top
says so: click **Restart to update** and the app closes and reopens a few seconds later, already updated. Or do
nothing, and it updates quietly the next time you close it. Settings (⚙) → **Updates** shows your version and
**What's new**. Want new things sooner? Tick *Get early test versions* there (they may have rough edges).
Every new version, test ones included, is also posted in the **early editions** forum in our Discord server, with
what changed: reply there to talk about it or say what broke.

## Your books

The first time you open the app it asks where your books are:

- **I don't use Calibre**: the app keeps your library for you, in `Documents\Archivist Prime Library`. Drag
  e-book files onto the window, or click **Add books…**. The title, author, series and cover come from the book
  itself. Right-click a book to remove it.
- **I use Calibre**: pick your Calibre library folder (the one with `metadata.db` in it). Dragging books onto the
  window adds them through Calibre, and right-clicking a book can remove it from Calibre (it goes to Calibre's
  trash bin for 14 days). Close Calibre first for either.
- **Kobo readers**: if your Kobo's progress shows up in Calibre (for example with the Kobo Utilities plugin), the
  app sees it. Opening a book where your Kobo is further along asks whether to jump there. You can also tick
  Settings → Library → *When my Kobo is plugged in…* to read progress straight from the Kobo over USB, and right-click a book → *Send to Kobo* to copy it over.
- **Kindle readers**: right-click a book → *Send to Kindle* to copy it over (EPUBs are converted for the Kindle,
  which needs Calibre installed).

You can switch later in Settings → **Library**.

The app reads **EPUB** and **PDF** books. MOBI and AZW3 files (older Kindle formats) need converting to EPUB
first; the free Calibre app can do that. Books bought from some stores are copy-protected and can only be read
in the store's own app.

## Reading

- **Right-click a book** for more: mark it read or unread, rate it, put it on a Hardcover shelf (Want to Read,
  Currently Reading, Paused, Did Not Finish…), fix its Hardcover match, or remove it.
- **Ratings:** when you finish a book, the app asks for stars and an optional review, and puts them on your
  Archivist Prime shelf (and the club reading, if you read it with the club).
- **Highlights and notes:** select text to highlight it or add a note. ✎ at the top (or H) lists them, and you can
  export them. They stay on your computer.

- Click or tap the right or left edge of the page, use the arrow keys, or scroll the mouse wheel to turn pages.
- **]** next chapter, **[** previous chapter, **T** the chapter list, **M** the menu, **Esc** back to your books.
- The menu (or **⚙**) has the theme (light, sepia, dark), text size, font, line, letter and word spacing and
  margins. The fonts include **Atkinson Hyperlegible**, **Lexend**, **Andika** and **OpenDyslexic**, which some
  people with dyslexia or low vision find easier to read.
- Your place is saved in every book. The bottom of the page shows *Chapter 3 of 25* and how far in you are.

### Page turner

Pair the remote with your PC like a Bluetooth keyboard, open a book, and press its buttons. Most remotes work
straight away. If yours doesn't, open ⚙ → **Page turner**: the test box shows what each button sends, and
**+ Add key** next to an action lets you press the button to use for it. Remotes with a mode switch work best in
"keyboard", "arrow" or "page up/down" mode.

### Chapter numbers

The app counts chapters the way the printed book does: it skips the cover, copyright page and acknowledgements,
and when a book is split into parts it counts the chapters, not the parts. If a book's count doesn't match the
book club's (say the club counts the prologue as chapter 1), click *Chapter N of M* at the bottom of the page and
set the right numbers. It only changes that book.

**Omnibus editions** (books 1–3 of a series in one file) are split into their books, so the bottom of the page
shows *Book 2 · Chapter 3 of 25*, and each book counts and syncs as its own book.

## Backups

Settings → Library → **Back up…** saves your settings, places, highlights and ratings to one file; **Restore…**
brings them back (after a reinstall or on a new PC). A backup is also saved every week in
`Documents\Archivist Prime Backups`.

## Syncing (optional)

Nothing leaves your computer unless you turn it on in Settings → **Sync**.

**Archivist Prime (our Discord bot):** click **Link to Archivist Prime** and sign in with Discord in the browser
window that opens. From then on:

- books you read appear on your `/shelf` in the server (private unless you tick the sharing box), and are marked
  finished when you reach the end;
- if you've joined the club's reading of the book, your chapter progress keeps the reading up to date and opens
  the sprint threads as you reach them (when the app's chapter count matches the club's; if it doesn't, the app
  tells you, and the chapter-number fix above sorts it out);
- if you open a book the club is reading and you haven't joined, the app asks whether you'd like to join. It never
  joins for you.

**Hardcover:** click **Connect Hardcover** and **Approve** in the browser. No account keys or setup needed. Books
you read are marked *Currently reading*, your page is kept up to date, and they're marked *Read* at the end. If
the app can't find the book, or only finds a version hardly anyone has on Hardcover (often a duplicate), it asks
you when you open the book instead of guessing, and nothing is sent until you answer. You can change a match any
time in Settings → Sync.

## Questions

Ask in the book club's Discord server. Bugs in a new version: reply to its post in the **early editions** forum.

## What's new

Each version's changes are listed on the [releases page](https://github.com/tsckaay/Archivist-Prime-eReader/releases).

The reading fonts are used under the SIL Open Font License 1.1: OpenDyslexic by Abbie Gonzalez, Atkinson Hyperlegible
by the Braille Institute of America, Lexend by the Lexend Project Authors and Andika by SIL International.
