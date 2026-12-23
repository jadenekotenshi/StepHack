# StepHack

A native OPENSTEP 4.2 front end for NetHack and its relatives. It is not a tiles interface: the game still runs
unmodified in its tty mode, inside a terminal window StepHack provides, and StepHack adds the conveniences around it.

**Status:** runs on OPENSTEP 4.2 (i386 confirmed). Every game below except dNetHack has been started and played from it; a new game added to the table is marked "(untested)" in the New Game menu until it has been. dNetHack is new and has not been run on the VM yet.

## What it does

- **Runs the game for you.** Pick a game from *Game > New Game*, which lists the games found on this machine (it looks again
  when you switch back to StepHack, after Preferences, or with *Look for Games Again*; at start-up it plays the one you played
  last); StepHack starts the program on a pty with a terminal
  description it knows the window really supports (colours, cursor addressing, line drawing for `DECgraphics`).
- **Number pad movement without a number pad.** The cursor keys move, Home / PgUp / End / PgDn are the four diagonals, and
  Shift runs. With the game's `number_pad` on these send the digits; with it off, the vi keys. The game needs no changes.
  A real keypad works as it always did. *Game > Keypad* switches the mapping if you change `number_pad` in play.
- **`number_pad` on by default.** If your options file doesn't set `number_pad`, StepHack adds `OPTIONS=number_pad:1` to
  it (switch this off in Preferences).
- **Line graphics by default.** If your options file sets no symbols (`DECgraphics`, `symset`, `IBMgraphics`), StepHack adds
  `OPTIONS=DECgraphics` so walls are drawn as lines (also switchable in Preferences). Anything you have set yourself, in
  either direction, is left alone.
- **An options window.** *Game > Options...* (Cmd-O) lists the game's options as switches, pop-up menus and fields,
  grouped by topic, and saves them to its options file. It keeps your comments, other directives (`MSGTYPE=`,
  `MENUCOLOR=` ...) and layout, and changes only the option you touched; an option set back to the game's own default is
  removed from the file. The lists are in `schemas/` (one per game) and are compiled in.
- **Scores.** *Game > Scores...* (Cmd-S) shows the latest or the best finished games from the game's `xlogfile`, as a
  table, and the game's own high-score list (`-s` and `-s all`); it is text you can select and copy. Games that keep no
  `xlogfile` show only the high-score list.
- **Colours.** *Preferences > Colours* switches the terminal between black on white (as OPENSTEP's own applications) and
  white on black (what the games are written for: much of what they show is yellow). Open windows follow at once.
  Whichever you pick, colours are nudged to stay legible on it (`core/colours.c`): yellow, cyan and white are darkened on a
  light background, blue and black lightened on a dark one, keeping their hue.
- **Bold text.** *Preferences > Bold text* chooses how bold is drawn: the font's own bold face when it has one of the same
  width (the default), overstrike (the glyph drawn twice a point apart, which suits a bitmap font but smears an outline
  one, and curses games print inventory letters in bold), or only a brighter colour.
- **Closing a game saves it.** Closing the window of a game in progress tells the game to hang up, which every *hack answers
  by saving and exiting; StepHack keeps the terminal open until the game has gone (and kills it only after thirty
  seconds). *Preferences > Closing a game* can make it ask first: *Save and Close*, *Close Without Saving* (the game is
  lost) or *Cancel*.
- **Wizard and explore mode.** *Game > New Wizard Mode Game* and *New Explore Mode Game* start any installed game with its
  `-D` or `-X` option (the window title says so). Explore mode is open to everyone; a game may refuse wizard mode to a user
  it has not been told about (NetHack 3.6 and later list them as `WIZARDS=` in the `sysconf` file in the game's data
  directory) -- the refusal stays in the window, which is not closed for a failed game.
- **System settings.** *Game > System Settings...* edits the few settings in a game's `sysconf` file that matter with
  several users: who may use wizard mode (`WIZARDS`), explore mode (`EXPLORERS`) and the shell escape (`SHELLERS`), how many
  games may run at once, seduction and the dump file. The file belongs to root and should be group-writable by wheel
  (`chgrp wheel` and `chmod 664` as root); the window changes it in place when you can write it, and otherwise shows it
  read-only and says why. Only the games that read a `sysconf` (NetHack 3.6.7, 5.0, EvilHack, SpliceHack, Hack'EM) offer it.
  Every save first copies the file, gzipped, to `~/.StepHack/backups/<game>/sysconf.old.ddMMMyyyy.hhmm.gz`
  (`.../nethack/sysconf.old.22Oct2026.1435.gz`; a copy of the same minute is kept as it is), in your home directory because the
  game's own directory is usually not yours to write to. *Clean Up...* deletes backups more than N days old (30 unless you
  change it; the date in the name decides, not the file time). It is compressed with the system's own `/usr/bin/gzip` (any newer gzip can unpack it), or `/usr/local/bin/gzip` if that is missing; with neither the copy is left uncompressed.
- **Command bar.** A row of buttons under the game (Pray, Name, Call, Loot, Chat, Enhance, Overview, Attrib) and a *More*
  menu (Force, Untrap, Turn Undead, Offer, Sit, Ride, Wipe, Rub, Dip, Invoke, Jump, Monster, Adjust, Conduct, Discoveries,
  Look Here, Redraw) type the command for you. They send extended commands, which every version takes whatever the
  movement-key setting is, and only the ones the game has (no Overview for Slash'EM).
- **The window closes with the game.** When a game ends normally (exit status 0) its window closes by itself; one that
  fails (a missing library, a terminal error) stays open so you can read what it printed. *Preferences* has a switch.
- **Endings.** When a game finishes, what it left on the screen (tombstone, final attributes and inventory, high scores) is
  saved as text under `~/.StepHack/endings` (the last 30 of each game). *Game > View Ending...* (Cmd-E) shows them; you can
  copy or save one.
- **Curses interface by default.** Where a game has it (every game here but Slash'EM), StepHack adds
  `OPTIONS=windowtype:curses` to an options file that doesn't name an interface, with line graphics (`symset:DECgraphics`,
  or `cursesgraphics` for SporkHack, JadeHack, dNetHack and UnNetHack) and, if unset, `color`, `guicolor`, `mouse_support`, `perm_invent`,
  `splash_screen` and `popup_dialog`. The window opens at 130 x 32 instead of 80 x 24 and the game runs under the `xterm`
  terminal description. A file that says `windowtype:tty` gets the plain interface; Preferences can turn curses off per game.
  The games must have been built with the curses interface.
  JadeHack is the exception to the options-file rule: it has an AppKit window port of its own, so StepHack always names the
  terminal interface on its command line (`-wcurses`, or `-wtty` if the file says `windowtype:tty` or Preferences has curses
  off), which wins over anything in the options file, and leaves `windowtype` in `~/.jadehackrc` alone. A `windowtype:appkit`
  there does not start the AppKit window inside StepHack. That window is started on its own, from a shell (`jadehack -w appkit`)
  or from the Workspace Manager by running `JadeHack.app`.
- **Line drawing.** Walls drawn with `DECgraphics` are painted as real lines, whatever font you use.

## Games

| Game | Program | Data directory | Options file |
|---|---|---|---|
| NetHack 3.6.7 | `/usr/local/bin/nethack` | `/usr/local/lib/nethackdir` | `~/.nethackrc` |
| Slash'EM 0.0.7E7F3 | `/usr/local/bin/slashem` | `/usr/local/slashemdir` | `~/.slashemrc` |
| NetHack 5.0 | `/usr/local/bin/nethack5` | `/usr/local/lib/nethack5dir` | `~/.nethackrc` |
| EvilHack 0.9.3 | `/usr/local/bin/evilhack` | `/usr/local/lib/evilhackdir` | `~/.evilhackrc` |
| SpliceHack 1.2.0 | `/usr/local/bin/splicehack` | `/usr/local/lib/splicehackdir` | `~/.splicehackrc` |
| Hack'EM 1.3.2 | `/usr/local/bin/hackem` | `/usr/local/lib/hackemdir` | `~/.hackemrc` |
| NetHack 3.4.3 | `/usr/local/bin/nethack343` | `/usr/local/lib/nethack343dir` | `~/.nethack343rc` (see below) |
| UnNetHack 6.0.17 | `/usr/local/bin/unnethack` | `/usr/local/share/unnethack` | `~/.unnethackrc` (`~/.nethackrc` while that is absent; a new one starts from the game's `unnethackrc.default`) |
| SporkHack 0.6.5 | `/usr/local/bin/sporkhack` | `/usr/local/lib/sporkhackdir` | `~/.sporkrc` (`~/.nethackrc` while that is absent) |
| dNetHack 3.26.0 | `/usr/local/bin/dnethack` | `/usr/local/lib/dnethackdir` | `~/.dnethackrc` |
| JadeHack 1.22.2 | `/usr/local/bin/jadehack` | `/usr/local/lib/jadehackdir` | `~/.jadehackrc` (`~/.nethackrc` while that is absent) |

These are where the [openstep-pkg](https://github.com/jadenekotenshi/openstep-pkg) packages install them. All three
locations can be changed in *Preferences*. More variants
SporkHack, JadeHack, dNetHack, UnNetHack, EvilHack, SpliceHack, Hack'EM and the 3.4.3 package are built on ncurses, so they are run under the
stock `xterm` terminal description instead of StepHack's own termcap entry; *Preferences* has a *Terminal* field to change
that for any game (`stephack` selects StepHack's own entry).

## Notes for whoever changes the menus

This AppKit does not retain the menus it is given: it keeps bare pointers to the main menu, the submenus and the Windows and
Services menus and uses them whenever the application is focused. An autoreleased menu is therefore freed when its pool is
drained, and focusing the app then crashes it (the system log, `/usr/adm/messages`, says `message respondsToSelector: sent to
freed object`). `AppController` holds every menu it makes (`-keepMenu:`) for the life of the program. Menus built before the event
loop only survived because the main pool is never drained.

## Diagnosing terminal problems

If a game draws wrongly, `touch ~/.StepHack.pty` and start the game: everything it writes is also saved, untouched, in
`~/.StepHack.ptylog` (started afresh for each game; the first line says which `TERM` it ran under). Delete the flag file
to stop. `touch ~/.StepHack.trace` additionally logs key events, as in the other apps.

NetHack 3.4.3's package builds the curses interface (a patched game that starts in curses; `OPTIONS=windowtype:tty` gives the plain
one) and installs the game as `nethack343`. It reads `~/.nethackrc`, the same file as NetHack 3.6.7 and 5.0, and the three do not
understand each other's options (3.4.3 has `cursesgraphics`, the later ones `symset`), so StepHack runs it with
`NETHACKOPTIONS=<home>/.nethack343rc`, which 3.4.3 takes as the name of its options file, and edits that file instead.

## Building

On a development machine (macOS or Linux), the portable part builds and its tests run:

    make test          # key mapping, options-file editing, option lists, score tables, terminal emulation
    make session-smoke # a game session end to end on a real pty with a fake game (also runner-smoke, ending-smoke)
    make lint        # rejects anything OPENSTEP 4.2's compiler can't take
    make check-objc  # syntax-checks the Objective-C against the host's SDK

On OPENSTEP 4.2 (gcc 2.7.2):

    make -f Makefile.openstep test
    make -f Makefile.openstep
    make -f Makefile.openstep install      # into /LocalApps
    make -f Makefile.openstep dist-fat     # an i386 + m68k + SPARC installer package

## Layout

- `core/` - portable C89 with no I/O and its own tests: the key mapping, the options-file editor, the option lists and the game table.
- `schemas/` - the option lists, one text file per game; `tools/gen_schemas.py` compiles them into `core/schema_data.c`.
- `term/` - the terminal emulator (shared with StepTTY, StepSSH and RatChat).
- `app/` - the Objective-C application.

## License

MIT; see `LICENSE`. The games themselves have their own licenses and are not part of this repository.
