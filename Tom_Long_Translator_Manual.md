# Tom Long Translator and Asset Editor: User Manual

This manual covers the two tools for localising *Tom Long – The Time Adventure* (1994):

* **Part I – Tom Long Translator** (`Tom_Long_Translator.py`) for all the game's **texts**: dialogues, object
  names, speech bubbles, exit names, and the program's verbs, replies and menus.
* **Part II – Tom Long Asset Editor** (`Tom_Long_Asset_Editor.py`) for all the game's **graphics**:
  backgrounds, characters, animations, item icons, the interface, the intro and the foreground masks. It is
  for pictures that contain German words, or anything else you want to change.

Both tools read the original game folder without changing it, and write the changed game files to a separate
folder. They can share that output folder (see §23).

---

## Contents

**Part I – Tom Long Translator**

1. [What you need](#1-what-you-need)
2. [Starting and opening the game](#2-starting-and-opening-the-game)
3. [What can be translated](#3-what-can-be-translated)
4. [The main window](#4-the-main-window)
5. [Editing a translation](#5-editing-a-translation)
6. [Limits and checks](#6-limits-and-checks)
7. [Speech bubbles longer than 24 characters](#7-speech-bubbles-longer-than-24-characters)
8. [Dialogues: tree, HTML export and play-through](#8-dialogues-tree-html-export-and-play-through)
9. [Autosave and the translation files](#9-autosave-and-the-translation-files)
10. [Building the translated game files](#10-building-the-translated-game-files)
11. [Testing your translation in the game](#11-testing-your-translation-in-the-game)
12. [Keyboard shortcuts](#12-keyboard-shortcuts)
13. [Tips](#13-tips)
14. [Troubleshooting and FAQ](#14-troubleshooting-and-faq)
15. [Reference: limits at a glance](#15-reference-limits-at-a-glance)

**Part II – Tom Long Asset Editor**

16. [What the Asset Editor does](#16-what-the-asset-editor-does)
17. [Starting and opening the game](#17-starting-and-opening-the-game)
18. [The window](#18-the-window)
19. [Browsing, palettes and animations](#19-browsing-palettes-and-animations)
20. [Exporting images](#20-exporting-images)
21. [Editing images in a paint program](#21-editing-images-in-a-paint-program)
22. [Importing edited images](#22-importing-edited-images)
23. [Saving the changed game files](#23-saving-the-changed-game-files)
24. [Rules and limits for graphics](#24-rules-and-limits-for-graphics)
25. [Asset Editor troubleshooting and FAQ](#25-asset-editor-troubleshooting-and-faq)

---

# Part I – Tom Long Translator

The Translator shows every translatable text of the game, line by line, laid out exactly as the game will
show it. It checks the translation against the game's limits, saves your work automatically, and writes the
translated game files. For dialogues it can also draw the whole conversation as a tree, export it as a web
page, and let you play it through as in the game.

## 1. What you need

* **Python 3.8 or newer with tkinter** (the standard Windows installer from python.org includes it; on Linux
  install your distribution's Tk package, for example `python3-tk`). No other packages are needed.
* **The original German game files.** The translator reads the German texts from them and never changes
  them. ENGINE.EXE in particular must be the **untouched German original** (88 902 bytes); see §3.5.

Start it with:

```
python Tom_Long_Translator.py
```

You can also double-click the file on Windows.

---

## 2. Starting and opening the game

1. Click **Open game folder…** and choose the folder of the German game.
2. The translator reads everything translatable from it and loads any translations you have already made
   (see §9).
3. The first file appears. Use the **drop-down** at the top left to switch between the files.

If ENGINE.EXE in the folder is not the German original (for example because it is already translated), a
warning explains this, and only the program texts are left out; everything else can still be translated.

---

## 3. What can be translated

The drop-down lists the sources in this order. Each entry shows its progress, for example
`Dialogue DIAL01A.DLG (12/40)`.

### 3.1 Items: `ITEMS.ITM` (names and speech)

* **Object names**, shown when the pointer is over an object or an inventory item. Maximum **16 characters**.
* **Speech bubbles** of the objects' scripts: what Tom says when you look at, take, use, walk to or talk to an
  object. Each bubble holds **24 characters**; longer translations are split automatically (§7).

### 3.2 Scripts: `PROCS.CMD` (speech)

The speech bubbles of the 32 global scripts (cut-scenes, room starts and so on). Same 24-character rule.

### 3.3 Room exits: `*.ROM` (names)

The names of exits shown under the pointer, from every room file. Maximum
**15 characters**.

### 3.4 Dialogues: `*.DLG`

All 58 conversations: each **NPC line** and the player's **choices** (up to 3 per exchange).

* **Length:** a line can be up to 255 bytes, and the files are rebuilt, so translations may be longer or
  shorter than the German.
* **Wrapping:** the game wraps the text at 32 columns.
* **Window size:** the dialogue window shows **16 lines** per exchange. These count the NPC line, a blank
  line, and each choice with a blank line between choices.

### 3.5 Program: `ENGINE.EXE` (verbs, replies, menus)

| What | Limit |
|---|---|
| The **verb names** shown under the pointer on the buttons: Walk, Look, Take, Use, Talk, Load, Save | the length of the German word |
| **Tom's default replies** when an object has no script for a verb | the length of the German text, at most 24 characters |
| **The menus:** Save menu, Load menu, quit question, "save failed", "load failed" | all strings of one menu together must fit in the space of the German menu; within it, lines can be longer or shorter |

These texts are changed in place inside the program, so the limits above apply. A line break inside an
ENGINE.EXE text is shown and typed as `\n`.

The program's error messages (for missing files and so on) are deliberately not offered for translation.

---

## 4. The main window

```
┌──────────────────────┬───────────────────────────────────────────────────────────┐
│ [Open game folder…]  │  CONTEXT CARD  (where this text appears, the whole        │
│ [drop-down: file   ] │  exchange or script, the current line highlighted)        │
│ ▬▬▬▬▬▬▬▬ progress    │                                                           │
│ 12 / 40 in this file │  Original (German) —     Translation (English) —          │
│ · 830 / 2400 in game │  as in the game          as in the game                   │
│                      │  ┌──────────────────┐    ┌──────────────────┐             │
│ ● NPC  Hallo Tom …   │  │ 32 columns, game │    │ type here        │             │
│     ○ 1. Ja          │  │ line breaks      │    │                  │             │
│     ○ 2. Nein        │  └──────────────────┘    └──────────────────┘             │
│ ○ NPC  …             │  [← Prev] [Next →] [Skip untranslated →]                  │
│   (list of entries)  │  [Dialogue tree] [Play through]   3/40 (12 done) [Build…] │
│                      │  this string: 41/255 bytes · node on screen: 9/16 lines   │
└──────────────────────┴───────────────────────────────────────────────────────────┘
 status bar
```

* **Entry list (left):** every text of the current file.
  * ● green = translated, ○ grey = not yet.
  * Choices are indented under their NPC line; speech bubbles are indented under their object's name.
  * Click an entry to edit it.
* **Progress:** this file, and the whole game.
* **Context card:** shows where the text is used.
  * **Dialogues:** the whole exchange, with the current line highlighted. Each choice shows where it leads:
    to another exchange (`→ 0x01a4`), back to the start, or to the end of the conversation
    (`→ END (result -1)`).
  * **Items and scripts:** the whole script around the bubble, as readable commands (`IF_FLAG 112`,
    `WALK_TO 140, 120`, `SAY "…"`, `DIALOG DIAL05B` …), with short notes. That tells you who is speaking and
    when. Item numbers are shown with their names.
  * **Room exits:** the room the exit leads to.
  * **Program texts:** the other verbs, replies or menu lines, and the limit.
  * A badge on the right names the kind of text and its limit, for example `SAY · LOOK (bubble 24)` or
    `OBJECT NAME (max 16)`.
* **The two panels** are 32 fixed-width columns, the width of the game's dialogue window. Both show the text
  with **the game's own line breaks**:
  * dialogues wrap the way the game wraps them;
  * speech bubbles show one line per bubble;
  * names show one line.

  These breaks are only for display; they are never saved.
* **Fit line** (below the buttons): the size of the current text against its limit. It turns **red** when
  something is wrong (§6).

---

## 5. Editing a translation

* Type your translation in the right-hand panel. The display re-wraps as you type, so you always see the
  game's layout.
* **Enter does nothing:** the game has no line breaks; lines wrap by themselves.
* **Paste** turns line breaks and tabs in the pasted text into spaces.
* An entry with an empty translation stays German in the game. To "translate" a text into the same words,
  type it again.
* **Undo/redo:** Ctrl+Z / Ctrl+Y (up to 200 steps per entry).
* **Right-click** menu: Undo, Redo, Cut, Copy, Paste, Delete, Select All.
* **Copy:** you can copy from the German panel too (Ctrl+C); copied text never contains the display-only
  breaks.
* The cursor steps over display breaks, so arrow keys, Backspace and Delete behave as in a single line.
* **Navigation:**
  * **← Prev / Next →** (Ctrl+← / Ctrl+→): the previous or next entry;
  * **Skip untranslated →:** the next entry that has no translation yet (it wraps around to the start of the
    file);
  * the drop-down: another file.

---

## 6. Limits and checks

The translator knows the game's limits and checks them as you type (in the fit line) and again before
building.

| Check | Fit line | When building |
|---|---|---|
| Character not in code page 437 (for example `…` `“ ”` `’` `–` `€`, or letters of other alphabets) | red, "prohibited: …" | **error**: must be fixed |
| Control characters (line break, tab) | red | **error** |
| Object name over 16 / exit name over 15 / program text over its limit | red | **error** |
| A word longer than 24 characters in a speech bubble | red | **error** |
| ENGINE.EXE menu needs more bytes than the original | red | **error** |
| Dialogue line over 255 bytes | red | warning |
| A word longer than 32 characters in a dialogue (the game stops drawing there) | red | warning |
| Dialogue exchange or menu taller than 16 lines | red | warning |

* **Errors** block building and are listed so you can fix them.
* **Warnings** mean the text will not show completely in the game. You can build anyway, for example to look
  at it in the game.
* **Characters:** the game uses the PC's built-in font. Every code-page-437 character works, including
  `ä ö ü ß é è à ç ñ`, `¿ ¡`, `£` and `¥`. Use straight quotes `"` and `'`, three dots `...` instead of `…`,
  and `-` instead of `–`.

---

## 7. Speech bubbles longer than 24 characters

A speech bubble (`SAY`) holds 24 characters. A longer translation is **split automatically** at spaces:
* into as few bubbles as possible;
* as evenly as possible.

Each part is shown in turn, followed by a pause, the way the game shows its own "1... 2... 3..." telephone
countdown.

* The fit line shows the split, for example
  `47 characters · 2 bubbles: Ich glaube, das ist | keine gute Idee.`.
* The panel shows one line per bubble.
* Only a single word longer than 24 characters is an error.
* **Pause between parts:** 20 game ticks, about 2.2 seconds. To change it, edit `SPLIT_WAIT_TICKS` near the
  top of `Tom_Long_Translator.py` (one tick ≈ 0.11 s).
* **Position:** each part appears where the original bubble did. Bubbles that the game places "at the mouse
  pointer" follow the pointer, so if you move the mouse during the pause, the second part appears in a
  different place. That is how the game works.
* ITEMS.ITM and PROCS.CMD are rebuilt with corrected internal offsets.

---

## 8. Dialogues: tree, HTML export and play-through

These buttons are active when a dialogue is selected.

### 8.1 Dialogue tree

**Dialogue tree** opens the whole conversation as an expandable tree:

* **Exchanges:** each exchange is numbered (#1, #2 …) and written out once, under the first choice that
  reaches it. Other ways to the same exchange are shown as **↪ links**; "↪ back to the start (#1)" means the
  choice returns to the beginning.
* **Endings:** **■** marks the end of the conversation, with its result. If the game script that starts the
  dialogue uses the result, the tree tells you which **game flag** it sets, for example
  `ends · result -1 → procedure 7: sets flag 112` (an invented example).
* **Untranslated lines** are shown in **orange**, in German; translated lines show your translation.
* The header shows the progress, the number of exchanges, and **which scripts start this dialogue** (an
  object and verb, or a procedure).
* **Double-click a line** to edit it in the main window.
* **Double-click a ↪ link** to jump to that exchange.
* **Expand all / Collapse all.**
* The tree updates itself while you type in the main window.

### 8.2 HTML export

* **Export HTML…** saves the tree of this dialogue as one web page; **Export all dialogues…** saves all 58 in
  one page with a table of contents.
* The page has collapsible exchanges, clickable links, German lines marked **DE**, and light and dark modes.
  It is handy for proof-reading, or for sharing with someone who doesn't have the translator.
* After saving, the translator offers to open the page in your browser.

### 8.3 Play through

**Play through** walks through the conversation as in the game:

* **The screen:**
  * a black 32-column screen shows the NPC line and the choices, wrapped and spaced as in the game's dialogue
    window, with a blank line between replies;
  * untranslated lines show in orange.
* **Moving through it:** click a choice to follow it. **← Back** goes one step back, **Restart** goes to the
  beginning, and **Edit this line** opens the current NPC line in the main window.
* **The status line** counts the lines against the 16-line limit (red when too long) and the lines still in
  German.
* At an ending it shows the result and the flag it sets.

---

## 9. Autosave and the translation files

Your work is **saved automatically on every change**. There is no Save button and nothing to lose when you
close the window. The translations are kept in small text files (JSON, UTF-8) **next to the German files** in
the game folder:

| File | Contents |
|---|---|
| `DIAL01A.dlgtrans.json` … (one per dialogue) | dialogue translations (same format as the earlier DLG Translator, so its files are picked up) |
| `ITEMS.trans.json` | object names and item speech |
| `PROCS.trans.json` | script speech |
| `ROOMS.trans.json` | exit names |
| `ENGINE.trans.json` | program texts |

* **Back up** your translation by copying these files.
* **Move** a translation to another computer by putting them next to the German game files there.
* **Share work:** several translators can work on different files and combine the JSON files.

Only translated entries are stored. An entry you clear goes back to German.

---

## 10. Building the translated game files

1. Click **Build translated files…** (or press Ctrl+S).
2. Every file with at least one translation is checked.
   * **Errors** are listed and stop the build: fix them first.
   * **Warnings** (text that won't fit on screen) are listed, and you can choose to build anyway.
3. Choose an **output folder**. This must **not** be the game folder itself, because the translator needs the
   German originals there; it refuses that folder.
4. The translated files are written under their **original names**:
   - each `.DLG` you translated;
   - `ITEMS.ITM`, `PROCS.CMD`, `ENGINE.EXE`;
   - the `.ROM` files whose exit names you translated.

   Untranslated lines inside them stay German.

Building never changes the German originals or your translation files. You can build as often as you like.

---

## 11. Testing your translation in the game

1. Make a **copy** of the game folder.
2. Copy the built files from the output folder **over the originals in the copy**.
3. Play the copy, either:
   * with **DOSBox**, as the original game (`TOMLONG.BAT`); or
   * with the [**TomLongEngine**](https://github.com/havas79/tom-long-engine) Python engine: `python tomlong.py "path\to\the\copy"`. It reads the
     translated files, including the translated ENGINE.EXE.

Useful while testing:
* Use the **dialogue tree** to see which object or room starts a conversation, and the **context card** to
  see which script says a line.
* The bug-fix patch **TOMFIX.COM** can be applied to the translated ENGINE.EXE; it changes only 3 bytes that
  contain no text.

---

## 12. Keyboard shortcuts

| Keys | Effect |
|---|---|
| Ctrl+→ / Ctrl+← | next / previous entry |
| Ctrl+S | build translated files |
| Ctrl+Z / Ctrl+Y | undo / redo |
| Ctrl+X / Ctrl+C / Ctrl+V | cut / copy / paste |
| Ctrl+A | select all |
| Right-click in a panel | edit menu |
| Double-click in the dialogue tree | edit the line / follow a ↪ link |

---

## 13. Tips

* **Work through dialogues with the context card visible:** you see the choices and where they lead, which
  helps keep the replies consistent.
* **Watch the "node on screen" count** in the fit line. Long NPC lines plus three long choices quickly exceed
  16 lines. Shorten the NPC line first; the choices are what the player must read to decide.
* **Names (16) and exits (15) are short:** prefer short words ("Door", "Key", "Stairs").
* **Program texts can't grow:** verbs and default replies keep the German length. The badge and the fit line
  show how many characters each one has.
* **Speech bubbles can be long,** but each part should make sense on its own, because it is read separately.
* **Proof-read in a browser** with **Export all dialogues…**: German leftovers are marked DE.
* **Use Play through** to check a conversation's flow quickly without starting the game.

---

## 14. Troubleshooting and FAQ

**"ENGINE.EXE is not the original German ENGINE.EXE (translated already?)"**
The program texts are read from the untouched German EXE. Put the original ENGINE.EXE in the folder you open.
Your translations from `ENGINE.trans.json` load automatically.

**"Nothing to translate"**
The folder holds no `.DLG`, ITEMS.ITM, PROCS.CMD or `.ROM` files. Choose the game folder itself.

**What is the difference between "Next" and "Skip untranslated"?**
**Next** goes to the following entry, translated or not. **Skip untranslated** jumps over entries that
already have a translation, to the next one still in German, and continues from the start of the file at the
end.

**Do I have to translate everything before building?**
No. Untranslated lines simply stay German in the built files.

**The second part of a split bubble appears in another place.**
That bubble is shown at the mouse pointer (the game's own rule). If you move the mouse during the pause, the
next part follows it.

**My text shows strange symbols in the game.**
A character outside code page 437 got in (often typographic quotes or `…` from a word processor). The fit line
and the build check name it; replace it.

**A dialogue line is cut off in the game.**
Either the exchange is taller than 16 lines (see the fit line or Play through), or a single "word" (for
example a long run of dots or dashes without spaces) is longer than 32 characters.

**Can I edit my translations outside the translator?**
Yes. The `*.trans.json` files are plain UTF-8 JSON (key → text). Close the translator first, or reopen the
folder afterwards.

---

## 15. Reference: limits at a glance

| Text | File | Limit | Longer allowed? |
|---|---|---|---|
| Dialogue NPC line / choice | `*.DLG` | 255 bytes; wraps at 32 columns | yes (files are rebuilt) |
| Dialogue exchange on screen | `*.DLG` | 16 lines (NPC line + blank + choices with blanks between) | warning only |
| Speech bubble (SAY) | ITEMS.ITM, PROCS.CMD | 24 characters per bubble; longer text is split; no word over 24 | yes (split, files rebuilt) |
| Object name | ITEMS.ITM | 16 characters | no |
| Exit name | `*.ROM` | 15 characters | no |
| Verb name | ENGINE.EXE | length of the German word | no |
| Default reply | ENGINE.EXE | length of the German reply, max 24 | no |
| Save / Load / Quit menus, error messages | ENGINE.EXE | whole menu within the German menu's bytes; 16 lines on screen | within the menu only |
| Characters | all | code page 437, no control characters | — |

---

# Part II – Tom Long Asset Editor

## 16. What the Asset Editor does

The Asset Editor shows every picture in the game, organised by where it is used.

* **Looking at things:** you can browse the pictures with the right colours and play the animations.
* **Editing:** you **export** pictures as PNG files, change them in any paint program, and **import** them
  back.
* **Saving:** it writes the changed game files, re-packing them in the game's own formats.

Typical uses in a translation:
* replacing German words painted into backgrounds, signs and item icons;
* changing the interface buttons;
* editing the intro.

---

## 17. Starting and opening the game

* **Needs:** Python 3.8+ with tkinter, plus the **Pillow** module (`pip install pillow`). Without Pillow the
  editor says so when you open a folder.
* **Start:** `python Tom_Long_Asset_Editor.py`, or double-click it.
* **Open:** click **Open game folder…** and choose the game folder. The editor reads GRAFIK.PLB, SYSTEM.PLB,
  the `.NPC` files, ANIMS.ANI, ITEMS.ITM, the `.ANM` files, TITEL.ACF/TITEL.ACP and MASKS.MSK, and the room
  files to find out which room uses what.

The game folder is never changed.

---

## 18. The window

```
┌──────────────────────────────────────────────────────────────────────────────────┐
│ [Open game folder…]  [Export selected…] [Import PNG…] [Revert]                    │
│                      [Export all…] [Import folder…]    3 images changed  [Save…]  │
├────────────────────────────┬─────────────────────────────────────────────────────┤
│ ▸ Backgrounds (GRAFIK.PLB) │ Zoom [Fit]  Palette [Room MAIN (background 00)]     │
│ ▸ Cursors (SYSTEM.PLB)     │ [▶ Play]  fps [8]                                   │
│ ▾ Characters (*.NPC)       │ ┌─────────────────────────────────────────────────┐ │
│   ▾ PLAYER.NPC             │ │                                                 │ │
│     ▸ animation 0 (8 fr.)  │ │          preview (checkerboard =                │ │
│ ▸ Animations (ANIMS.ANI)   │ │          transparent)                           │ │
│ ▸ Items (ITEMS.ITM)        │ │                                                 │ │
│ ▸ UI graphics (*.ANM)      │ └─────────────────────────────────────────────────┘ │
│ ▸ Intro (INTRO.EXE)        │ information: size, palette, draw offset,            │
│ ▸ Foreground masks         │ export file name, changed or not                    │
└────────────────────────────┴─────────────────────────────────────────────────────┘
 status bar
```

**The tree (left)** lists all the images:

| Group | Contents |
|---|---|
| **Backgrounds (GRAFIK.PLB)** | the room pictures, numbered, with their size and the rooms that use them |
| **Cursors (SYSTEM.PLB)** | the mouse pointers |
| **Characters (*.NPC)** | each character (and the rooms where it appears) with its animations: 0 walk left, 1 walk right, 2 walk away, 3 walk toward, 4 standing |
| **Animations (ANIMS.ANI)** | the room animations, numbered, with their rooms |
| **Items (ITEMS.ITM)** | each object by number and name, with its 32×32 inventory icon and, where it has one, its room sprite |
| **UI graphics (*.ANM)** | the verb buttons, the Load/Save buttons and the inventory arrows |
| **Intro (INTRO.EXE)** | the 104 frames of the animated title (TITEL.ACF) |
| **Foreground masks (MASKS.MSK)** | per room, the cut-outs drawn in front of the characters (table edges, door frames …) |

Changed images are marked **✎** in orange. The counter at the top right shows how many images are changed.

**The preview (right):**
- shows the selected image, a contact sheet of a group's images, or an animation;
- transparent pixels (colour 0 of sprites) are shown as a checkerboard;
- the information line below gives the image's size, palette, draw offset, notes and its export file name.

---

## 19. Browsing, palettes and animations

* **Selecting:** click an image to see it enlarged. Click a group to see all its images at once (up to 120).
* **Zoom:** *Fit* (as large as fits) or 1×–8×, always with sharp pixels.
* **Palette:** game pictures store colour numbers, not colours, so the same image can look different with
  another palette.
  * The editor picks the **palette of the room** where the image is used, as the game shows it.
  * Room palettes use the 16 system colours for colours 0–15.
  * You can choose another palette from the list: a background's own file palette, any room, a cursor's
    palette, or the intro palette (TITEL.ACP). That is useful for images used in several rooms.
  * The palette choice only affects the display and export, never the image itself.
* **▶ Play** plays an animated group:
  * character animations and UI graphics run at the chosen **fps**;
  * room animations follow their own step list, with the frame positions of the game;
  * the intro title is built up frame by frame with its original timing and pauses at the end before
    repeating.
* **■ Stop** stops playback; selecting something else stops it too.

---

## 20. Exporting images

| Button | What it exports |
|---|---|
| **Export selected…** with one image selected | that image as a PNG; you choose the file name |
| **Export selected…** with a group selected | all images below it, into a folder you choose |
| **Export all…** | every image in the game into one folder |

When exporting more than one image, you also get:
* each animation as an animated **GIF**, for reference;
* the palettes used, as **GIMP palette files** (`palettes/*.gpl`).

Exported images are **8-bit indexed PNGs** carrying the game palette, with colour 0 marked transparent for
sprites. The files are named by what they are, so they can be imported again automatically:

```
backgrounds/grafik_07.png          characters/player/anim0_frame03.png
cursors/system_02.png              animations/anim012/frame04.png
items/item045_icon.png             items/item045_room.png
ui/lookb_frame1.png                intro/titel_frame017.png
masks/mask_01a2c0_48x24.png
```

---

## 21. Editing images in a paint program

The game draws with a palette of 256 colours. An edited image must therefore **stay an indexed (palette)
image with the same palette**.

* **Use a paint program that keeps indexed colour,** for example GIMP, Aseprite, GraphicsGale or Pro Motion.
* **Don't convert to RGB.** If your program does (for example when pasting a photo), convert back with the
  game palette:
  * in GIMP, *Image ▸ Mode ▸ Indexed ▸ Use custom palette*;
  * then choose the matching `.gpl` file from the export's `palettes` folder, with dithering off.
* **Keep the image size:** for example, a background stays 320×160 (or its own size), an icon stays 32×32.
* **Colour 0 is transparent** in sprites (characters, animations, room sprites of items, cursors, UI
  graphics, masks). Paint with colour 0 where the background should show through.
* **Backgrounds:** colours 0–15 are replaced by the game's 16 system colours when the room is shown. Use the
  room palette (`room…`) when editing, so you see what the player will see.
* **Painted-in text:** use colours already in the picture and an 8×8 or similar pixel font, so it fits the
  game's look.

---

## 22. Importing edited images

* **Import PNG…** replaces the **selected image** with a PNG you choose.
* **Import folder…** goes through an exported folder (with the same file names and sub-folders) and imports
  every PNG that has changed. Unchanged files are ignored, and refused files are listed.

**What is checked.** The import is strict, so nothing can come out with wrong colours in the game:

| Check | If it fails |
|---|---|
| The PNG is 8-bit indexed | refused, with the hint to save as indexed with the game palette |
| It has exactly the image's size | refused ("must stay W×H") |
| Every colour it uses equals the game palette's colour at that index (for one of the game's palettes) | refused, naming the first mismatching colour numbers |

* **Changed images:** an imported image that differs from the original is marked ✎ and counted.
* **Unchanged images:** importing an unchanged image clears its mark.
* **Revert** restores the original of the selected image, or of every image in the selected group.

Imports are held in memory until you save; closing the editor without saving discards them. Keep your edited
PNGs, so you can import them again at any time.

---

## 23. Saving the changed game files

1. Click **Save changed game files…**.
2. Choose an output folder. It must **not** be the game folder; the editor refuses it, because it needs the
   originals there.
3. Only the files that contain changed images are written, under their original names (for example
   `GRAFIK.PLB`, `ITEMS.ITM`, `PLAYER.NPC`, `ANIMS.ANI`, `LOOKB.ANM`, `TITEL.ACF`, `MASKS.MSK`).

**Working together with the Translator.** If the output folder **already contains a file of the same name**,
the image changes are applied **on top of that file**.

* So you can save into the **same output folder** the Translator builds into.
* A translated ITEMS.ITM keeps its translated names and speech, and gets your new icons.
* The editor lists the files it updated this way.

Recommended order when changing both texts and graphics:
1. Build the texts with the Translator into an output folder.
2. Save the graphics with the Asset Editor into the same folder.
3. If you rebuild texts later, build them again, then save the graphics again; the Translator builds from the
   German originals, so it replaces ITEMS.ITM.

**Re-packing.** Pictures are written back in the game's formats:
- run-length-compressed sprites;
- re-linked frame tables in `.NPC`, ANIMS.ANI and ITEMS.ITM;
- PowerPacker-compressed intro frames.

Images may compress to a different size than before; that is allowed, and the offsets are corrected.

Then copy the output files over the originals in a **copy** of the game and test, in DOSBox or with the
[**Python engine**](https://github.com/havas79/tom-long-engine).

---

## 24. Rules and limits for graphics

| Rule | Why |
|---|---|
| Image sizes can't change | the game stores and draws them at fixed sizes (sprites keep their width, a multiple of 4, and their draw offsets) |
| Indexed colours only, from the game palette | the game has no true colour; the import refuses other colours |
| Colour 0 = transparent in sprites | the game skips colour 0 when drawing sprites, masks, cursors and buttons |
| Background colours 0–15 become the system colours | the game replaces them with the interface colours in every room |
| One background can be used by several rooms | check the room list in the tree; the change shows in all of them |
| The intro frames must fit in 64 000 bytes after compression | INTRO.EXE reads all frames with one 64 000-byte read; the editor refuses to save if they don't fit (keep big new areas simple, so they compress well) |
| Masks follow their background | a mask must match the background picture behind it, or the cut-out will show the old picture |

---

## 25. Asset Editor troubleshooting and FAQ

**"This tool needs Pillow"**
Install it with `pip install pillow` (on Windows `py -m pip install pillow`), then start the editor again.

**"The image is RGB, not indexed"**
Your paint program saved it in true colour. Convert it to indexed with the game palette (§21) and save again.

**"… colours used don't match any game palette"**
Some pixels use a colour that isn't exactly the game palette's colour at that index. Typical causes:
- antialiasing, blur or smooth scaling;
- pasting from another picture;
- the program reordering or optimising the palette when saving.

Turn those off, convert with the game's `.gpl` palette, and save without palette optimisation.

**"Size is … but this image must stay …"**
Crop or extend the canvas back to the original size, without scaling.

**The colours look wrong in the preview.**
Choose the palette of the room where the image appears in the **Palette** list. Items and animations that
appear in several rooms may look slightly different in each.

**My change doesn't show in the game.**
Check that:
- you copied the saved file into the game copy you are playing;
- the image you changed is the one the room uses (see the room names in the tree);
- for item graphics, the ITEMS.ITM in the game copy is the one the editor wrote.

**Can I edit the high-resolution title pictures (TITEL1.PCX, TITEL2.PCX)?**
They are not in the editor. They are 16-colour 640×480 PCX files (4 bit planes). A paint program that saves
that exact PCX variant should work, but this hasn't been tested with INTRO.EXE; keep a backup.
