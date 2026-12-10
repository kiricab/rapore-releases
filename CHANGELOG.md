# Release notes

**English** | [日本語](./CHANGELOG.ja.md)

Only changes that are visible to you are listed here.

## v0.9.0

**"Recurring topics" now lists the things you talked about, not the verbs and adjectives around them.** Until now, any word written often could show up as a topic, including words like "improve" or "tired" and, in Japanese notes, fragments of verbs and adjectives such as "考え" or "忙しい". rapore now checks each word's part of speech and keeps the nouns, so the list reads as what you discussed with that person.

- In Japanese, nouns such as "相談" (consultation), "引き継ぎ" (handover), and "働き方" (way of working) are kept, and verbs and adjectives are left out.
- In English, words that are clearly verbs, adjectives, or adverbs are left out. A singular and its plural (such as "review" and "reviews") are counted as one topic when both appear in your notes.
- As before, everything is worked out on your computer. Nothing is sent anywhere.
- After you open rapore, the first person card you view may take a moment longer to show its topics.

**The download is about 15 MB larger**, because it now includes the dictionary used to tell nouns apart.

Everything you have recorded carries over untouched.

Known limitations

- **macOS 13 Ventura or later is required** (as of v0.6.0).
- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).
- In English, recurring topics are counted word by word, so a phrase such as "design reviews" shows up as "design" and "reviews".
- Recurring topics leave out the person's name as it is registered in rapore, but not nicknames or other ways of writing it.
- Telling a noun from a verb is not always possible from the words alone, so an occasional verb may still appear, or a noun may be missed.
- In Japanese, words written only in hiragana (such as "やりがい") are not shown as topics.

## v0.8.1

**Fixed the person's own name showing up in "Recurring topics".** rapore already left the name out, but only when it appeared on its own. When the name was written together with a title, as in "山田課長" (Section Chief Yamada), or when only part of a name was used, it could still appear as a topic. The name is now left out in these cases too, and the rest of the phrase (such as "課長") is still counted.

Everything you have recorded carries over untouched.

Known limitations

- **macOS 13 Ventura or later is required** (as of v0.6.0).
- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).
- In English, recurring topics are counted word by word, so a phrase such as "design reviews" shows up as "design" and "reviews".
- Recurring topics leave out the person's name as it is registered in rapore, but not nicknames or other ways of writing it.

## v0.8.0

**See the topics that keep coming up with each person.** The person card now has a "Recurring topics" section, right below the mood trend. It lists the words that come up most in your 1-on-1s with that person, with the number of sessions each one appears in. It looks at your notes, topics, and tags, and gives more weight to words that come up with this person more than with others, and to recent sessions over older ones.

- It appears once you have recorded three sessions with that person.
- Click a topic to show only the sessions that mention it. A bar above the timeline shows how many match; click "Clear" there to see all sessions again.
- Everything is worked out on your computer. Nothing is sent anywhere.

**Security updates.** The editor and the app's foundation (Electron) have been updated to versions with security fixes, including a fix to how the editor handles pasted content.

Everything you have recorded carries over untouched.

Known limitations

- **macOS 13 Ventura or later is required** (as of v0.6.0).
- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).
- In English, recurring topics are counted word by word, so a phrase such as "design reviews" shows up as "design" and "reviews".

## v0.7.0

**You can now choose how headings look in your notes.** In Settings → General, "Note style" offers two choices, with a preview right below it:

- **Standard** (default): the same look as before.
- **Emphasized headings**: heading 1 gets a bold underline and heading 2 a bar on its left, so heading levels are easy to tell apart. Text sizes stay the same as Standard.

The style applies to session notes and the four profile fields, both while reading and while editing.

**Fixed the hint text in the editor.**

- When you turned a line into a heading (for example by typing `# `), the field's hint showed at heading size, wrapped onto several lines, and could run past the right edge. The hint now appears only while the field is empty, and an empty heading simply shows "Heading 1", "Heading 2", and so on.
- Typing seven or more `#` in a row created a heading level that does not exist, which made the hint stack vertically and made Backspace seem to stop working. It now becomes heading 6.

**Privacy policy updated** ([PRIVACY.md](./PRIVACY.md)). What rapore stores and sends has not changed.

- Section 5 (encryption): rapore will keep relying on your computer's disk encryption (FileVault / BitLocker) instead of encrypting the database itself, and the policy now explains why: if an app-level key were lost, no one, including us, could recover your records. The earlier note that at-rest encryption was on the roadmap has been removed.
- Section 12 (new): the Japanese version is the governing text; the English version is a reference translation.

The documents in this repository (README, installation guide, privacy policy, license, release notes) now open in English by default. The Japanese versions are the `*.ja.md` files.

Everything you have recorded carries over untouched.

Known limitations

- **macOS 13 Ventura or later is required** (as of v0.6.0).
- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.6.0

**rapore now requires macOS 13 Ventura or later.** We moved the app's foundation (Electron) to a newer version that still receives security fixes. **v0.6.0 will not open on macOS 12 Monterey or earlier.** To check your version, choose Apple menu → "About This Mac". If you are on 12 or earlier, update macOS first, or keep using v0.5.2 until you can (your records stay where they are).

**Filtering search by tag now stays easy to use as your tags grow.**

- Only your 12 most-used tags are shown at first; open the rest with "Show all".
- When you have many tags, type in "Find a tag" to narrow them down on the spot. Press Enter to keep picking more.
- The tags you pick are gathered right below the heading, and picking several now says "matches any" so it is clear what you will get.
- Tags that no session uses any more (which would always return nothing) are no longer shown.
- The filters are now ordered person → period → tag.

Also fixed: after deleting a session or a person, the tag list could stay out of date.

Everything you have recorded carries over untouched.

Known limitations

- **macOS 13 Ventura or later is required** (as of v0.6.0).
- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.5.2

**Fixed a bug where the new-version notice did not appear while rapore was left open.** Even with "Tell me about new versions" turned on, rapore used to check only when it started, so if you kept it running without quitting, the notice could stay away for days. Now it lets you know as soon as the daily check is due, even while rapore stays open. rapore still contacts the internet for this at most once a day.

If you are on v0.5.1 or earlier and have not seen the notice yet, quit rapore and open it again to trigger the check.

Everything you have recorded carries over untouched.

Known limitations

- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.5.1

**Fixed a bug where the save status ("Unsaved…" / "Saved") on a member's page stayed on screen.** After you finished editing a profile field, "Unsaved…" could keep showing even though your changes had in fact been saved (nothing you recorded was lost). "Saved" now disappears after a few seconds, and in the left panel it appears below **« Collapse** instead of next to the name, team, and role, so it no longer hides the member's name. If a save fails, that message still stays until you notice it.

Everything you have recorded carries over untouched.

Known limitations

- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.5.0

**The member list is now a grid of cards.** Each member gets a card with a large icon, and the cards fill the width of the window. If you prefer the previous one-row-per-member layout, choose **List view** with the toggle above the list. rapore remembers your choice the next time you open it.

**You can now read and edit a profile in a wider view.** On a member's page, click **Expand** above the profile (Values & motivation / Career direction & goals / Strengths, working & communication style / Personal context) to open all four fields side by side in two columns. Long entries that were hard to read in the narrow left panel are easy to take in, and you can edit them right there (changes are saved automatically). The member's icon, name, and mood trend are shown alongside.

**Fixed a bug where clicking another profile field while editing one sometimes failed to open it.**

Everything you have recorded carries over untouched.

Known limitations

- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.4.1

**The macOS version is now notarized by Apple.** The first time you open a downloaded copy of rapore, you no longer need the Terminal command (`xattr`) or a trip to System Settings. macOS just asks “"rapore" is an app downloaded from the Internet. Are you sure you want to open it?” — click **Open** and it starts.

There are no changes to the app's features. Everything you have recorded carries over untouched.

Known limitations

- **The Windows version is not code-signed yet**, so Windows shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.4.0

**The AI you already use can now work with your rapore records (AI access, off by default).** From an AI client that runs on your machine — Claude Desktop, Claude Code, Cursor, Codex CLI, and so on — you can save what was said in a 1-on-1 as a record, or have it read past sessions and suggest topics for the next one. No more copy-and-paste back and forth. Turn it on under **Settings → AI access**, then use the “Copy” button to paste the snippet shown into your AI client. Steps are in [INSTALL.md](./INSTALL.md).

- **It is off by default.** Until you turn it on, the route does not exist at all.
- Permission comes in two steps. Turning it on only lets the AI create and edit records and read member names, roles and teams. To let it read record **bodies**, turn on “Also allow reading” separately.
- **rapore itself sends nothing**, but **whatever records your AI reads go to that AI’s provider (Anthropic, OpenAI, and so on).** See section 4 of [PRIVACY.md](./PRIVACY.md).
- AI that runs in the cloud, such as ChatGPT connectors, cannot use it.

**The app can now tell you when a new version is out (off by default).** It asks you once, on first launch. When turned on, it checks only the latest version number, at most once a day — none of your records or your reports’ details are sent. You can switch it under **Settings → General** at any time.

**Search can now be narrowed to one person.** The filters (person, tag, date range) now sit in a column to the left of the results, so the results start near the top of the screen. Archived members can be picked too.

**rapore no longer runs twice at once.** Opening it again while it is already running brings the existing window to the front.

Everything you have recorded carries over untouched.

Known limitations

- The app is not code-signed, so your OS shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.
- **AI access has not yet been verified on a real Windows machine.** If it does not work for you, please let us know in [Issues](../../issues).

## v0.3.2

**Editing a past session now changes only the part you clicked.** Clicking the date or a topic used to swap the whole card into an editor, turning the notes you were reading into an input box. Now the date, topics, tags and notes are each edited in place, with the cursor already in the field you pressed.

**Clicking a topic or tag no longer collapses the card.** Previously, pressing a topic on an open card folded it away and the notes you were reading disappeared. To collapse a card, use the chevron on the right or click the empty part of its heading.

**You can see and change “today’s read” from the heading of an open session.** The level now appears as a word — “Energized”, “A bit spent” — instead of only a colored band, and pressing it lets you pick a different one. Sessions without a read show “+ Read”.

**Deleting a session has moved to the “⋯” menu.** Open the session and use “⋯” at the top right (the confirmation step is unchanged).

Everything you have recorded carries over untouched.

Known limitations (unchanged from v0.2.0)

- The app is not code-signed, so your OS shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.

## v0.3.1

**Fixed the “today’s read” picker wrapping onto a second line in English.** The last of the seven levels dropped to its own row, so the levels no longer read as one scale — and widening the window did not help. The level names are now shorter words (`Very spent` to `Very lively`). **Japanese is unchanged.**

Everything you have recorded carries over untouched.

Known limitations (unchanged from v0.2.0)

- The app is not code-signed, so your OS shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS support is Apple Silicon (M1 and later) only.

## v0.3.0

**You can now record “today’s read” with each 1-on-1.** Pick one of seven levels (very drained → very energized) in the session editor. Press the same one again to clear it. **This is your own impression, not a performance rating.**

**Each person now has a mood trend chart.** It sits on their card, so you can see how the last session compares with earlier ones, or notice someone who has been low for a while. The chart is readable by shape and height as well as color, so it still works if colors are hard to tell apart.

**You can give each person a photo.** Faces in the list make people easier to find. Drop an image onto the avatar, or click it to pick a file. You can undo a change right after making it. **Images are stored in the database on your machine and never transmitted.**

**The app now keeps a copy of your data before an upgrade changes it.** When an update changes how records are stored, rapore saves a full copy of the database first (the three most recent copies are kept; older ones are removed automatically). If the copy cannot be written, the app stops instead of touching your data. This does not replace your own backups, but it does protect you from losing notes during an update.

**Fixes**

- A session you were still writing could appear twice in the timeline. Fixed.

Known limitations (unchanged from v0.2.0)

- The app is not code-signed, so your OS will warn you the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS is supported on Apple Silicon (M1 and later) only.

## v0.2.0

**Fixed: sessions could not be deleted.** Opening a session and choosing "Delete" then confirming did nothing (this affected v0.1.0 and v0.1.1).

**Fixed: the Enter key that confirms Japanese IME conversion was treated as "save" or "add".** Typing a name in Japanese no longer adds the member the moment you confirm the conversion. This affected adding members, editing name and team, and entering tags.

**Topics and tags now use a chip input.** Type and press Enter to turn the text into a chip, and remove it with ×. **Pasting a comma- or newline-separated list adds every item at once**, which helps when copying from another note. Topics can be reordered by dragging.

**Search now has tag and period filters.** You can narrow sessions down by tag or date range without typing a keyword.

**The session list is easier to scan.** The topics you covered now stand out as the heading of each entry.

Known limitations (unchanged since v0.1.1)

- The app is not code-signed, so your OS shows a warning the first time you open it. See [INSTALL.md](./INSTALL.md).
- macOS builds are for Apple Silicon (M1 or later) only.

## v0.1.1

**Fixes the macOS build refusing to launch with "rapore is damaged and can't be opened."**

The macOS build of v0.1.0 shipped with a code signature that did not match the contents of the app bundle. macOS therefore treated the downloaded app as damaged and offered no option other than moving it to the Trash. **The app itself was never damaged.**

**If you have v0.1.0, please replace it with this build.** Your data lives separately from the app, so nothing is lost when you replace it.

The app is still not code-signed, so you will still see an OS warning on first launch. See [INSTALL.md](./INSTALL.md) for how to open it — **a reliable Terminal command has been added to those instructions.**

The Windows build is unchanged from v0.1.0.

## v0.1.0

First release.

- Add, edit, archive, and permanently delete the people you have 1-on-1s with
- Record 1-on-1 sessions (date, notes, topics, tags). Notes are edited in a Markdown WYSIWYG editor and saved automatically as you type
- Per-person timeline for browsing past sessions in order
- Keyword search across notes, topics, and tags for everyone at once
- Member dashboard showing four profile fields next to the session history
- Automatic backup to a folder you choose
- English and Japanese (follows your OS locale by default)
- Everything stored in SQLite on your machine. Nothing is transmitted

**Known limitations**

- **macOS support is Apple Silicon only.** There is no build for Intel Macs ([INSTALL.md](./INSTALL.md))
- The app is not code-signed, so your OS will warn you the first time you open it ([INSTALL.md](./INSTALL.md))
- There is no automatic update. New versions must be downloaded manually
- The database file itself is not encrypted. Turning on FileVault (macOS) or BitLocker (Windows) is recommended
