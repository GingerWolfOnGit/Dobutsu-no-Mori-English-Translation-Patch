Animal Forest (Doubutsu no Mori, N64) - English translation bug-fix patch
=========================================================================
Version 20

English translation by Zoinkity (2010-12-02 release). This patch is the
translation plus fixes for crashes, freezes, save corruption, cut-off or
leftover Japanese text, and lines copied from the GameCube version that
don't match the N64 game.

Goal: keep the N64 game as it was. Nothing from the GameCube version is added
(no tailor, designs, dock, island, museum, mayor or wishing well). Dates and
events follow the Japanese N64 script.

Technical details for every fix, and the tests behind them, are in
TECHNICAL-NOTES.txt.


Installing
----------
Patch file:  "Animal Forest (EN) bugfix v20 - apply to Doubutsu no Mori (J).bps"
Apply it to the clean Japanese ROM:
    Doubutsu no Mori (J) [!], 16 MB, .z64
    MD5 a4f7c57c180297b2e7ba5a5feb44fe0b
Patched result:
    MD5 440b40c0ccb5f8b7bddfc2d97d550b41

The BPS already contains the translation. Do not apply it on top of an
English ROM. A ready-patched .z64 is also included.

- Saves from any earlier version of this patch work unchanged.
- Delta (iOS) and other Mupen64Plus-based emulators recognise the game and
  use FlashRAM saving, which it needs. The ROM's header CRC is unchanged.


All changes so far
==================

Crashes, freezes and softlocks
------------------------------
- Lucky-fortune greetings: six villager greetings (one per personality)
  left an empty text box that could never be closed. They now end normally.
- Aerobics instructor: two lines printed junk such as ":*:-" and froze the
  game. Fixed.
- Loading a character: the screen could stay black while the town loaded,
  usually on the first load of a new day. It came from a letter-reading bug
  in the translation. Fixed.
- Date-dependent crash: on some dates (for example Wed 25 Nov 2026) the game
  froze while loading the town. Fixed, and tested on 24 dates including
  every holiday event.
- Full pockets: catching a fish or bug with full pockets froze on "Should I
  swap it for something else?" (the music kept playing). Fixed.

Save and memory safety
----------------------
- Long English text overflowed its memory buffers (over 4,000 cases in
  testing), which could corrupt memory and saves. The game's own length
  check, which the translation had switched off, is back on.
- Resetting a villager's catchphrase wrote past its 7-byte slot into that
  villager's quest data (78 of 218 villagers). Fixed.
- The catalog wrote long item names past their slots and into the next
  category's page counters. Fixed.

Text that was cut off, overflowing or missing
---------------------------------------------
- 849 letters and bulletin board posts were cut off mid-sentence, because
  the N64 keeps only 96 bytes and the text had been pasted from the
  GameCube version. All are rewritten to fit, even with the longest names.
- Letter greetings and signatures fit ("Notice forNoah" is now "Dear Noah,").
- Dialogue layout: lines that ran past the edge of the box were rewrapped.
  5-line pages (the last line was never shown) were split. Doubled spaces
  were removed. Times keep their zero ("9:05", not "9:5").
- Item names in dialogue are no longer cut to 10 letters ("That's
  mesmerizin." is now "That's mesmeric paper.").
- 172 item names longer than the 16-letter pocket label were given shorter
  names ("Mesmeric Paper", "Popsicle Tee", "T. Rex Skull"). The full list is
  in source/item_renames.tsv. The misspellings "Tyranosaurus" and "Gingam"
  are fixed.
- Nook's catalog shows whole item names ("Classic Hutch", "Washroom Sink")
  instead of the first 10 letters.
- Bulletin board treasure posts show the buried item's name. Before, it was
  blank ("It's , in the 1 acres").
- Prices and other values in villager talk showed as "ああああああ" (Wart
  Jr's bag game, villagers selling furniture, other towns' names, sale
  dates). They now show the real value.
- Resetti's long "Today's the day" speech showed Japanese after your name
  ("Noahえな"). It was slightly too long for the game's text buffer; a few
  filler words were trimmed. No other message can hit that limit.
- The Gyroid's default house message fits its 4 x 16 grid.

Japanese text that was never translated
---------------------------------------
- 225 dialogue messages, including first-meeting greetings, villagers who
  just moved in, "haven't seen you in N months" and more.
  translations-v5.txt lists them.
- 268 item names: all 127 gyroids, using their GameCube names, plus
  furniture, plants, bonsai and paintings.
- 200 words in the menu and string tables, "Pinstripe Paper", and the
  choices "Play, no saving" and "Quit, no saving".
- The letter screen prompts "Who's it to?" and "No addresses".
- The 16 warning bubbles in the pockets menu ("Your pockets are full, so
  you can't unwrap it!", "Deliveries can't be sold!", "Your letters are
  full! Throw one away?" and others).
- Symbols copied from the GameCube font that the N64 shows as Japanese
  letters ("/" in dates, a dash that showed as "gu", sun and skull marks).
- Result: no Japanese characters are left anywhere in the game's text.

Faithful to the N64 (GameCube content removed)
----------------------------------------------
- Characters who aren't in this game are no longer mentioned: Blathers and
  the town museum, Mabel and Sable, Kapp'n and the island, Tortimer,
  Wisp, Don Resetti, Blanca, Franklin and Farley. The Farway Museum, which
  you mail fossils to, is real in the N64 game and stays.
- Seasonal talk follows the N64 calendar:
  * White Day (March 14) instead of "Groundhog Day"
  * Children's Day carp streamers (May) instead of a "Harvest Festival"
  * fireworks every Saturday night in August instead of "July 4th"
  * moon viewing (the Harvest Moon, then the Thirteenth-Night Moon a month
    later) instead of a "meteor shower"; each moon line shows its own date
  * Sports Fair on April 20 and the second Monday of October
  * the New Year shrine instead of the "wishing well"
  * 24 seasonal lines that were blank are now translated
- The "tailor", "make your own patterns" and "beach at night" lines are now
  the N64 conversations they replaced.
- A line about a Game Boy Advance boat ride is back to the N64 tip about
  sneaking up on bugs.
- Bulletin board date notices and Mom's letters follow the N64 list.
- Quiz answers: "Fireworks Show", "Moon Viewing", "Christmas Eve".
- The "Adding Messages" notice uses N64 controls (Control Stick, not C Stick).

Dates
-----
- Every date, weekday and time in dialogue, notices and letters was checked
  against the Japanese.
- Nook's remodel letters: the shop closes two days before it reopens bigger.
  The letters now say "closed through Dec. 3" or "We'll reopen on Dec. 4".
  Before, they said "closing Dec. 3, 26", so it looked like the shop
  closed a day late.
- Happy Room Academy letters: no wide gap after "Score:", the date reads
  11-23-2026 like the bulletin board, and the letters are signed "HRA" (also
  "HRA" as the sender label in your pockets).

Villagers and characters
------------------------
- Answering a villager's "Should I move?" question no longer opens the
  catchphrase editor (whatever you typed became their catchphrase).
- Resetti's "Say it!" test: an almost-right answer ("Moles rul") now gets
  "Wrong! Try again!" instead of his "I read what you wrote there!"
  scolding. All 16 phrases fit the 10-character box and can be typed (see
  "Typing tips" below).

Bulletin board treasure posts
-----------------------------
- Acres are named like the town map: "Acre E-2" (row letter, column
  number), not "Acre 5-2". Posts that give one coordinate say "Row E" or
  "Column 2", not "in the 5 acres".
- Posts already on a board keep the text they were written with. Only new
  posts change.


Typing tips
-----------
Text entry limits: your name 6 characters, town name 6, catchphrase 4,
Resetti's phrase 10, request box 10. Spaces count.
- Capitals: type the letter, then press R to switch its case.
- "=": type "-" from the symbol page, then press R once (R cycles - = _).
- "+" and "\" are on the symbol page.
- Resetti's phrase must match exactly, capitals and spaces included.


Not changed on purpose
----------------------
- The space before a colon in clock times ("9 :05") is part of the font.
- Some lines describe GameCube-only things in passing (the Game Boy Advance
  and the island). They were left alone.
- Unused NPC names (Tortimer, Blathers and others) remain in an internal
  name list that no game code reads.
- Letters and posts already in a save keep their old text. The game stores
  them as finished text when they are sent.


Your save
---------
Animal_Forest_EN_bugfix_v20.sav is your save (character Noah) with:
- the town renamed from "Test" to "Mori" in all 53 places it is stored,
  in both the main copy and the backup copy, with checksums updated;
- the three treasure posts already on your board updated to the new acre
  wording ("Acre E-2", "Column 1", "Column 5").
It was checked by loading it in the emulator with v20. Back up your old
save before replacing it.


Version history
---------------
v1   Fortune-greeting softlock, aerobics freeze, string overflow, catchphrase
     overflow
v2   Black-screen crash when loading a character
v3   849 letters and posts rewritten to fit; Gyroid message; C Stick notice
v4   Greetings and signatures fit; 268 item names translated; non-N64
     characters removed
v5   All remaining Japanese text translated; GameCube symbols replaced
v6   Date-dependent crash; 24-date play test
v7   "Should I move?" editor bug; Happy Room Academy letter layout
v8   Dialogue layout pass (overflowing lines, 5-line pages, spacing, times)
v9   Full item names in dialogue; letter screen prompts
v10  Item names shortened to fit the 16-letter pocket label
v11  Prices and names that showed as "ああああ"; fixes to v9's name code
v12  Separate dates for the two moon-viewing events
v13  Item names in board posts and letters; "HRA" label
v14  Pockets warning bubbles translated
v15  Seasons, events and dates follow the N64 script
v16  Full-pockets swap freeze
v17  Resetti's rude-word check
v18  Whole names in Nook's catalog; Resetti's long speech
v19  Nook's remodel letter dates
v20  Board acres named like the town map


Files
-----
Animal Forest (EN) bugfix v20 - apply to Doubutsu no Mori (J).bps   the patch
Animal Forest (EN) [bugfix v20].z64      the patched ROM
Animal_Forest_EN_bugfix_v20.sav          your save, town renamed to Mori
README.txt                               this file
TECHNICAL-NOTES.txt                      each fix in detail, tests, rebuilding
bugfix-v20-source-and-tests.zip          build script, text sources, tests
text-changes-v4.txt, translations-v5.txt, text-changes-v15.txt
                                         old and new text for those versions
