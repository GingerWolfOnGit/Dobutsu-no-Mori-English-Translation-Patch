Animal Forest (N64) in English - Revised Translation
====================================================
Version 30

An English version of Animal Forest (Doubutsu no Mori, Nintendo 64, 2001),
built on Zoinkity's 2010 translation and extensively reworked.

Zoinkity's release made the game playable in English. This project goes much
further. It fixes the game code the translation broke (crashes, freezes,
save corruption, text overflowing its buffers). It also rewrites the
dialogue, letters and item names against the Japanese N64 script, so what
you read matches what happens in this version of the game. Lines carried
over from the GameCube version are replaced with what the N64 characters
actually say.


Goal
----
Keep the N64 game as it was. Nothing from the GameCube version is added:
there's no tailor, design, dock, island, museum, mayor or wishing well.
Dates, holidays and events follow the Japanese N64 script. Items that also
appear in the English GameCube Animal Crossing use their official English
names. N64-only items keep the translation's names.


Highlights
----------
- Crashes and softlocks fixed:
    - text boxes that couldn't be closed
    - a black screen when loading the town
    - date-dependent freezes
    - the full-pocket fish/bug swap freeze
- Safer saves: the game's own text-length check is back on, so long English
  text can't overflow memory or corrupt saves.
- No cut-off text:
    - names are never shortened mid-sentence; a full name gets a new line or
      page
    - long paragraphs are re-wrapped to fit, spread evenly and kept clear
      of the box's right edge
    - senders and dates on letters fit their labels
- Faithful to the N64 script:
    - holiday and event lines rewritten from the Japanese
    - the leftover Japanese is translated
    - spelling is fixed
- Items:
    - official English names
    - fixed swapped names: chess pieces, fossils, carpets and K.K. songs
    - every name fits the 16-letter pockets
    - villagers name the right item in trades and sales
    - raffle tickets carry their full name ("December Ticket")
- Acres are named like the town map ("Acre E-4") everywhere.
- Dates read naturally ("Dec. 9").
- Amounts have commas ("2,640 Bells") in dialogue, the Pocketbook, money
  bag names and the HRA score, and the shop's Pocketbook window lines its
  amount up with "Bells".
- Bulletin board posts fit the board's lines.
- Catchphrases you teach a villager can be up to 7 letters (the translation
  allowed 4).

Every change since v1, newest first, is in CHANGES.txt.


Installing
----------
1. Get a clean Japanese ROM:
     Doubutsu no Mori (J) [!], 16 MB, .z64 (big-endian)
     MD5 a4f7c57c180297b2e7ba5a5feb44fe0b
2. Apply this patch with a BPS patcher, such as Floating IPS (Flips,
   https://github.com/Alcaro/Flips) or an online BPS patcher:
     Animal Forest (EN) bugfix v30 - apply to Doubutsu no Mori (J).bps
3. Check the result:
     MD5 395cdb1071becbc17a6a2bea32529c7c

The BPS already contains the translation. Don't apply it to an English ROM.

Emulators
- Tested in Delta (iOS). Mupen64Plus-based emulators recognise the game and
  use FlashRAM saving, which it needs. The ROM header CRC is unchanged.
- Saves from any earlier version of this patch carry over.

Test save
- The save file used for initial testing has the player Noah and the town
  Mori. The town was named Test in earlier builds.


Repository layout
-----------------
build_fix.py
    Builds the patched ROM from the English translation ROM. Every fix is
    labelled (F1-F55).
text_rewrites.py, n64_text.py, jp_msg_*.py
    Dialogue rewrites and edits, checked against the Japanese
handbill_rewrites.tsv, letter-rewrites.txt, header_map.py, footer_map.py
    Letters, notices and board posts
item_renames.tsv, item_official.tsv
    Item names: shortened names, and official English names per name slot
reflow.py
    Re-wraps paragraphs that contain names or numbers so they fit the text
    box, and re-splits lines that reach too close to its right edge
scan_wide.py
    Lists dialogue lines wider than 214 px with names of typical length
text_layout_v29.txt
    The v28/v29 text layout (even line breaks, centred signs) as finished
    text, applied by build_fix.py
yaz0.py, yaz0enc.c
    Yaz0 decompressor and compressor for code and overlays
mkbps.py
    Simple BPS creator and checker
glyphw.json, jpcharmap.json
    Font glyph widths and the Japanese character map
test_*.py
    Static tests: message parsing, text-code units, letters and notices,
    call targets
unicorn/
    Tests that run the game's own code in Unicorn: name lookup, text
    fitting, item codes in dialogue, date helpers
harness/
    Mupen64Plus test scripts: boot, dates, events, saves, softlocks, message
    display
rewrite/, spellcheck/
    Working files for text rewrites and spelling checks


Building from source
--------------------
Requirements: Python 3, a C compiler, and for the tests unicorn and capstone
(pip install unicorn capstone).

    cc -O2 -o yaz0enc yaz0enc.c

    # Input: Zoinkity's English translation ROM (2010-12-02 release),
    # MD5 e0ed4128081ffa88be6d2c05284215f0 (some copies have the country
    # byte at 0x3E set to 'E'; set it back to 'J' to get this MD5)
    python3 build_fix.py english.z64 out/patched.z64

    # Tests
    python3 test_messages.py out/patched.z64
    python3 test_units.py    out/patched.z64
    python3 test_handbill.py out/patched.z64
    python3 test_calls.py    out/patched.z64
    python3 scan_wide.py     out/patched.z64

    # Patch against the clean Japanese ROM
    flips --create --bps-delta japanese.z64 out/patched.z64 out/patch.bps

The build checks the bytes it replaces before it changes them, so the wrong
input ROM stops the build instead of producing a broken one.


Versions
--------
CHANGES.txt has the full list of changes for every version.


Credits
-------
- This project: the bug fixes, code changes, text rewrites and revisions
  from v1 to v30 GingerWolf
- Zoinkity: the original 2010 English translation, including the English
  font, text engine changes and first translation of the script. This
  project wouldn't exist without it.
- Nintendo: Animal Forest / Doubutsu no Mori.
- Official item names were cross-checked with the ACSE item lists
  (https://github.com/Cuyler36/ACSE) and Nookipedia
  (https://nookipedia.com).


Legal
-----
This repository contains no ROM data. You need your own copy of the Japanese
cartridge's ROM. Animal Forest and Animal Crossing are trademarks of
Nintendo. This is a fan project and isn't affiliated with or endorsed by
Nintendo.
