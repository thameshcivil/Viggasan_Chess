# Vigaasan’s Chess Board

A chess puzzle trainer that looks like a printed chess book. Each puzzle is a
numbered plate with a framed diagram, and your moves are written into a
ledger beside it. It runs as a single web page, installs on a phone like an
app, works offline, and has no server or database.

- **Two built-in collections:** *Practical Chess Endings* (300 puzzles) and
  *Chess Strategy: Simplified* (108 puzzles plus 25 short lessons, in 10
  chapters).
- **Library tree:** every book and PGN file is a collapsible list:
  **file ▸ group ▸ puzzle numbers**, with solved counts at each level.
  It's the left column in landscape; on phones, tap **☰ Library**. The
  breadcrumb and a row of the current group's numbers stay above the
  board. **Prev / Next** continue from one group into the next.
- **Your own PGN files:** tap **+ Add PGN file** at the bottom of the
  Library, or use **ELO → Upload PGN file(s)**. Files are parsed in the
  browser and saved on that device only. To delete one, tap its 🗑 icon in
  the Library or in the ELO sheet.
- **Timer and rating:** each puzzle is timed. An Elo-style rating starts at
  1200 and moves once per puzzle, on your first result:
  - a clean solve counts fully;
  - hints and wrong tries count for less;
  - revealing the answer counts as a miss.

  Tap the **ELO** button for your rating, puzzles solved, accuracy, average
  solve time and rating trend.
- **Plate index:** the numbered squares in the Library let you jump to any
  puzzle:
  - green: solved
  - red: answer revealed
  - amber: opened, not finished
  - outlined: never opened
- **It remembers where you were** in each collection and chapter.
- **Light and dark themes** follow the phone's setting; **◐** overrides it.
  **⇅** flips the board.
- **Layouts:** in portrait everything stacks. On tablets and phones in
  landscape it becomes three columns: index, board, then the ledger.

## Put it online with GitHub Pages

1. Push every file in this folder to the root of the repository. That means
   `index.html`, `manifest.json`, `service-worker.js`, the `icon-*.png`
   files, `.nojekyll`, and `.github/workflows/build-apk.yml`.
2. Go to **Settings → Pages**. Set Source to "Deploy from a branch", choose
   branch `main` and folder `/ (root)`, then Save.
3. The site goes live at `https://<your-username>.github.io/<your-repo>/`
   within a minute or two.

Updates show up the next time you open the app, because the page is loaded
network-first and served from cache only when you're offline.

## Install it on a phone

**Android app (recommended):** the **Build Android APK** workflow runs on
every push to `main`. You can also start it from **Actions → Build Android
APK → Run workflow**. Open the latest run and download
**`vigaasans-chess-board-apk`** from **Artifacts**. Unzip it and install
`vigaasans-chess-board.apk`.

The app (in `android/`) is a full-screen WebView around the live site:

- **No browser bar, ever.** It's a WebView, not a Chrome tab, so there's no
  address bar, share button or ✕, and no `assetlinks.json` or domain setup.
- **Updates itself.** It loads the GitHub Pages site, so changes you push
  appear the next time you open the app. You rarely need a new APK.
- **Works offline** after the first launch.
- **Native touches:** **+ PGN** and **Restore backup** open the phone's file
  picker, and **Export backup** saves a `.json` file to your Downloads.

**Browser:** you can also open the Pages URL in Chrome and choose
**Add to Home Screen**.

### Moving your progress (backup & restore)

Each app and browser keeps its own progress. To move it, tap **ELO → Export
backup** where your progress is now. Then on the new app or device, tap
**ELO → Restore backup → Choose file**, pick the backup, and tap
**Restore**.

The backup includes your rating, solved puzzles and uploaded PGN files.

### Signing (optional)

Without setup, each APK build is signed with a one-off key. It works
normally, but to install a *newer* APK you must uninstall the old one first.
Export a backup before you do.

To make new APKs install straight over old ones, set this up once:

1. **Create a keystore:**
   `keytool -genkeypair -keystore vigaasan.keystore -alias vigaasan -keyalg RSA -keysize 2048 -validity 10000`
2. **Add repository secrets** under Settings → Secrets and variables →
   Actions:
   - `KEYSTORE_BASE64`: the output of `base64 -w0 vigaasan.keystore`
   - `KEYSTORE_PASSWORD`: your password
   - `KEYSTORE_ALIAS` (optional): only needed if the alias isn't `vigaasan`

Keep the keystore safe.

### Why the old app showed an address bar

The previous APK was a Trusted Web Activity, which is a Chrome tab without
the toolbar. Android hides that toolbar only after verifying the site
through `/.well-known/assetlinks.json` at the domain root, signed with a
stable key. Neither was set up, so Chrome fell back to showing the URL bar,
✕ and share button. The WebView app replaces it and has no toolbar at all.
Uninstall the old "Vigaasan" app once you've moved your progress.

## Settings (⚙)

- **Attempts per puzzle:** Unlimited, 1, 2, 3 or 5. When you run out, the
  answer is shown and the puzzle counts as missed.
- **Valid moves:** show or hide the dots marking where the selected piece
  can go.
- **Time per puzzle:** Off, 30 s, or 1 to 10 min. The clock counts down and
  turns red in the last 10 seconds. At zero the answer is shown and the
  puzzle counts as missed.
- **Opponent & replay speed:** Fast, Normal or Slow.
- **Sort topics:** Book order, A→Z, Z→A, Most puzzles, Most unsolved or
  Least completed. This sets the order of the topics (strategies, chapters,
  player groups) in every book and file. Prev and Next follow it, and the
  same control sits at the top of the Library.
- **Built-in books:** restore *Practical Chess Endings* or *Chess Strategy:
  Simplified* if you've removed them.
- **Reset answers:** results are kept per puzzle and can't be changed — a
  puzzle answered wrong stays wrong. Resetting works on a whole file (or all
  files): every puzzle in it goes back to blank. Your rating history and
  attempts are kept. The ↺ icon next to a file in the Library resets that file.

## Settings for each file

Every book and PGN file can have its own settings. Tap the **⚙** next to a
file in the Library, or tap the header **⚙**, which opens the settings for
the file you're on. Then use **Settings for** to choose a file or **All
files (defaults)**.

**Attempts and time per file:** in Settings, pick the file under **Settings
for**, then set its own **Attempts** (Unlimited, 1–5, 10) and **Time per
puzzle** (Off, 15 s – 15 min).

**Settings are always protected by a parent PIN.** The first time Settings
is opened the app asks you to choose a 4–8 digit PIN; after that the PIN is
asked every time. It can be changed but not removed.

- **Per file:** attempts, valid moves, time per puzzle, speed, topic order,
  Hint & Reveal, and wrong-move sound, vibration and shake.
- **Defaults:** each option shows **this file** if it's set for that file,
  or **default** if it follows the all-files setting. **Reset this file to
  the defaults** clears a file's own settings.
- **Sorting:** each open file in the Library also has its own **Sort
  topics** box.

## Wrong moves: feedback and "why"

A wrong move gives a short buzz, a vibration on phones, and a board shake
with a red screen-edge flash. Each can be switched off in Settings, per file.

The wrong move is played on the board for a moment. The pieces that punish
it **dance**, and the square under attack is marked. A short explanation is
shown, for example *"Your rook on a3 can be taken by the bishop on e7"*,
*"It leaves your queen on d4 open to the rook on d8"*, or *"It lets the
knight on f3 give checkmate"*. Then the position goes back. The correct
move is never shown. The explanation is saved with the attempt and shown
again when you open it.

## Parental control

In ⚙ Settings → **Parental control**:

- **Hint & Reveal:** choose **Allow**, **Hide** (the buttons disappear), or
  **Ask for PIN** (the buttons show 🔒 and need the parent PIN each time).
  Replaying the line of a puzzle you've already solved never needs the PIN.
- **Parent PIN** (4 to 8 digits): once set, it's also needed to open
  Settings, clear answers, remove books or files, reset progress and
  restore a backup, so a child can't switch the controls off.
- **Forgot PIN?** It can't be recovered. Clearing the app's storage removes
  it, along with this device's progress, so restore a backup afterwards if
  you have one.

## Attempts (wrong moves)

Each wrong move counts as one **attempt**. The "Attempts per puzzle" setting
limits them, and every one is recorded with:

- the move you played and the correct move;
- the position it was played in;
- the date and time.

**Per puzzle:** under the ledger, **Attempts (wrong moves)** lists them all,
and the heading shows the all-time count ("Attempts: 3"). Tap an attempt to
see that position on the board, with your move marked in red. The correct
move isn't shown until the puzzle is solved or its answer revealed; after
that it appears in green. **◀ Prev / Next ▶** step through the attempts, and
**Back to puzzle** returns to solving.

**Across puzzles:** **ELO → Recent attempts** lists the latest wrong moves
from all puzzles. Tap one to open that puzzle and view the attempt.

**Sessions:** below the attempts, each try at the puzzle is listed: solved,
answer shown, time's up, out of attempts, reset, or left unfinished.

All of this is kept through Reset, Clear answers and Reset progress, and is
included in backups. Only deleting the PGN file, or ⚙ Settings → **Clear
attempt history**, removes it.

## Deleting books and files

Every book and file in the Library has a 🗑 icon.

- **Uploaded PGN files** are deleted along with their progress.
- **The two built-in books** are only removed from the Library. Your
  progress in them is kept, and you can bring them back from ⚙ Settings
  (or ELO → Built-in books).

## Custom Positions tab

Tap **✎ Custom Positions** under the header.

1. **Set up the position.** Choose a piece from the palette and tap
   squares; tap a piece again to remove it, or use the ✕ eraser. You can
   also start from the starting position, an empty board, the puzzle
   you're currently on, or a pasted FEN. Choose the side to move.
   Castling rights are set automatically, and the app checks that the
   position is legal.
2. **Record the solution** by playing it on the board, both your moves and
   the opponent's replies. Undo removes the last move.
3. **Save** it with a title, a topic (strategy) and an optional note.

Saved positions appear in the Library under **My Positions**, grouped by
topic. They work like any other puzzle, with timer, rating, attempts and
reveal. The list in the tab lets you **Practise**, **Edit** or **Delete**
each one.

## Using your own PGN files

Each game needs a `[FEN "..."]` header and at least one move in the main line
to become a puzzle. Games without a FEN appear as text lessons (¶ in the
Library). If the `White` header is shared by several games, it becomes the
group name in the Library (for game collections like *Woodpecker*, that
groups the puzzles by player). Puzzle titles show "White – Black, Event" when
the file has event names, otherwise the `Black` header. Variations in parentheses are ignored,
and comments in `{...}` appear in the ledger. Removing a file in the stats
sheet also removes its progress.

## How solving works

Tap a piece, then its destination square; the legal destinations are dotted.

- **Wrong tries** shake the feedback line and let you retry.
- **Hint** marks the piece to move.
- **Reveal** plays out the rest of the line with the annotator's comments,
  keeping any moves you've already played.
- There is no per-puzzle reset. The first wrong move marks the puzzle
  **Wrong ✗** for good; once a puzzle has a result (solved, wrong or
  revealed) it is locked until its file is reset. **Show solution** still
  plays the line for a finished puzzle.

The opponent's replies play automatically.

## Credits

Built-in content comes from `Practical-chessendings.pgn` and
`Chess_Strategy_Simplified.pgn`. Move validation uses
[chess.js](https://github.com/jhlywa/chess.js) 0.10.3 from cdnjs. Fonts are
Newsreader and JetBrains Mono from Google Fonts. The Android app is a plain
Android WebView project (no extra libraries).


## Family link: monitor and play (parent's phone ↔ son's tab)

The same app runs on both devices. Your phone becomes the **parent's phone**
and gets two extra tabs: **👁 Monitor** and **⚔ Play**. The son's tab gets
**⚔ Play**. The two devices talk through the family's own free **Firebase
Realtime Database**.

**Monitor** shows:
- whether he is using the app now, or when he was last seen;
- **Today**: time practised, puzzles opened, solved, wrong and with the answer
  shown, wrong moves and hints, per file;
- puzzles per day for the last 7, 14 or 30 days, with the time spent each day;
- his rating trend, and solved / wrong / total for every book and PGN file;
- **tap a file** to see every puzzle in it, coloured: green solved, red
  wrong, pink answer shown, outlined opened, blank not opened (filter by each),
  grouped by topic. A small number on a square is how many wrong moves he
  made there. Tap a puzzle for its position, the full solution, each try and
  every wrong move on a board (his move red, correct move green, which move
  of the solution he got stuck on);
- an **Activity** list (all, wrong moves, Hint & Reveal, solved, settings).
  Tap a wrong move to see the position, the move he played (red) and the
  correct move (green), with the reason it was wrong.

**Play**: either device can send an invite: pick your colour, a clock
(none to 30 min each) and the start (a normal game, the puzzle open in the
Puzzles tab, or a pasted FEN). The other device accepts and you play live, with
draw offers, resigning, clocks and a chat with emoji and quick phrases.
Like chess.com, each player's bar shows the pieces they have captured and
their point lead (+N; pawn 1, knight/bishop 3, rook 5, queen 9), plus the
match score from all finished games (win 1, draw ½).

The tab saves what he does even without internet and sends it when it is
back online.

### Setting it up (once)
1. Go to <https://console.firebase.google.com>, **Add project** (Analytics
   isn't needed).
2. **Build → Realtime Database → Create database**, pick a location near you,
   start in **locked mode**. On the **Rules** tab, paste and **Publish**:
   ```json
   {
     "rules": {
       ".read": false,
       ".write": false,
       "families": {
         "$fid": {
           ".read": "$fid.length >= 20",
           ".write": "$fid.length >= 20"
         }
       }
     }
   }
   ```
3. **Project settings (⚙) → Your apps → Web (</>)**, register an app, and copy
   the `firebaseConfig` block (it must include `databaseURL`).
4. The family's config is built into the app, so there is nothing to paste.
5. On the **son's tab**: *This device is* → **Son's tab** → **Create family
   code**.
6. On **your phone**: *This device is* → **Parent's phone** → type the code →
   **Link**.

The 20-character family code is the key to your family's data: only devices
with the code can read it. Unlink in the same place.
