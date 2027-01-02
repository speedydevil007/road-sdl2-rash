ROAD RASH (the port) - Linux 64-bit and Steam Deck

This folder is the program only. It needs the original game's files, which
are not in it.

1. ADD THE GAME FILES
  Copy these from the original game into this folder, next to roadrash.sh:

      ROADRASH.EXE
      AUDIO/
      DATA/
      IMAGES/
      TEXT/
      port/assets/awe/        (the music's own instruments: six .sf2 files
                              made from AUDIO/MUSIC/*.SBK)

  In the release they are ready in 3-game-files/for-windows-and-linux/: copy
  everything inside that folder into this one (merge the port folder). Upper
  or lower case does not matter. Without them the game says which files are
  missing and stops. Only port/assets/awe may be left out: the music then
  plays with general instruments.

2. START
  Any 64-bit Linux (x86-64):
      chmod +x roadrash.sh roadrash-port      (once, if the copy lost the flags)
      ./roadrash.sh
  Nothing to install: the program carries its own SDL2 and runs on
  distributions from 2012 on (glibc 2.17 or newer: Ubuntu 14.04, Debian 8,
  CentOS 7, SteamOS and everything later). It uses the X11 or Wayland
  desktop and PulseAudio (PipeWire's included) or ALSA sound, whichever the
  system has.

  Steam Deck:
   a. Switch to Desktop Mode. Copy this folder, with the game files in it, to
      the Deck, for example to /home/deck/Games/roadrash. If you have
      2-linux-steamdeck.tar.gz, unpack that on the Deck instead and add the
      game files: the archive keeps the "executable" flags.
   b. If the flags were lost: right-click roadrash.sh, Properties,
      Permissions, tick "Is executable". The same for roadrash-port.
   c. In Steam: Games, "Add a Non-Steam Game to My Library", Browse, set the
      file type to "All Files", pick roadrash.sh, "Add Selected Programs".
   d. Start it from the library, in Desktop Mode or Gaming Mode. The Deck's
      own controls work as the gamepad below.
   e. F1 (options) and F12 (quit) are keyboard keys: give them to two back
      buttons in the game's controller settings in Steam, or use the
      on-screen keyboard (Steam + X).

  Tested without a window: scripted races give the reference result on
  Ubuntu 22.04, and the program starts through roadrash.sh and finishes a
  race on Ubuntu 14.04. Not yet played with a window and sound on a Linux
  desktop, and not yet run on a Steam Deck.

KEYS
  Arrow keys            steer, speed up, brake; move in the menus
  Enter                 confirm in the menus; in a race: kick
  Insert or keypad 0    in a race: swing (a punch, or the club or chain you hold;
                        hold it to keep punching)
  Space                 in a race: backhand
  Esc                   back; in a race: holds the race and asks, Esc again quits,
                        any other key goes on
  Pause                 pauses a race (any key goes on)
  Mouse                 in the menus: point to pick, click to choose
  N                     nitro, on the nitro bikes
  Other keys for the race: Restroom, Configure Input (in the game's own menus).
  Pick a control, then press the key you want for it. "Keyboard defaults"
  there puts the keys back. The gamepad follows: its buttons press whatever
  keys the controls have.
  Typed in a race       the original's cheat codes: xyzzy first, then for example
                        spoon! (nitro) or thwack! (a chain); all in MODS.md
  F1 or Shift+F10       options (the game pauses while they are open)
  F7                    mods: rivals, bikes, traffic, damage and more (also in
                        the options)
  F8                    in a race: stay on the bike, on or off (a cheat: crashes do
                        not throw you off; also in the options)
  F10                   toggle HUD style (classic dashboard / minimal)
  F11 or Alt+Enter      fullscreen or window
  F12                   quit at once

GAMEPAD (Xbox-style; several at once work too, and you can connect one at any time)
  Left stick or D-pad   steer (in race), navigate (in menus)
  Right trigger or A    speed up (in race), confirm (in menus)
  A                     also nitro, on the nitro bikes (the N key)
  Left trigger          brake (in race)
  B or right shoulder   kick (in race), back / cancel (in menus)
  X or left shoulder    swing: a punch, or the club or chain you hold (in race)
  Y                     backhand (in race)
  Start                 pause (in race), confirm (in menus)
  Back                  next music track (in race), back / cancel (in menus)
  A controller that does nothing: first see that "Game controller" is on in the
  options (F1). Then look for the lines with [pad] in port/userdata/last_run.log.
  If it says "unknown type", get the free list of controllers, gamecontrollerdb.txt,
  from https://github.com/mdqinc/SDL_GameControllerDB and put it into the game
  folder, where AUDIO and DATA are. Then start the game again. (Not in the web
  edition.)

OPTIONS (F1 / Shift+F10)
  Up/Down picks, Left/Right changes, Esc or F1 closes. With the mouse: point at a
  row and click its value (its < goes the other way); the wheel scrolls, the right
  button goes back. The options: mods (see below), fullscreen, picture
  filter, race resolution (1280x960 or 640x480), wide race view (Plus mode only:
  16:9, more road on each side, the dashboard in the middle), draw distance (Plus mode
  only: far or farthest shows the road and scenery 48 or 64 strips ahead in place of
  32, fading into the distance, from the next race on), vsync, music and effects
  volume, controller, controller rumble (hits, collisions and crashes), in-race music
  (off by default: a song of the soundtrack starts with each race in place of its MIDI
  music, and stops for the loading and the videos), menu music (the next song after
  each race; shuffle: a random song at the start, after each race and when a song
  ends; or always the same song), SoundFont (the instruments of the MIDI music: put
  other .sf2 files into port/assets and pick one; used from the next song), videos
  (standard, high-res or high-res upscaled: for the Steam edition's files; not in the
  web edition) and more. The list scrolls.

MODS (F7, or F1 and then Mods)
  How the rivals ride and fight (also as at another level), the number of riders,
  traffic, road and speed, bikes, damage to you. Left/Right goes through the
  ready-made choices, Enter opens every setting of a row, Esc goes back; the text
  below the list says what a row does and when it acts. "Reset to the original
  game" puts everything back. Kept in port/userdata/mods.ini.

SAVED GAMES (Restroom: Load Game, Save Game As)
  Both open a list. Save Game As: type a name and press Enter, or pick a save
  to replace. Load Game: pick a save. The saves are the .RRS files in
  port/userdata/saves; a save from elsewhere is loaded by copying its .RRS
  file there (or next to the program). Player Name in the Restroom takes a
  typed name. The web edition has no list: it keeps one save.

SOUND MIX (Restroom: Sound Mix)
  The game's own volumes: master, interface (the menu music), your engine, sound
  effects, game music (the MIDI music of the races), other engines and the police
  siren, each with a Mute box, and Swap speakers. Up/Down picks, Left/Right changes
  (Shift: by 1), Space mutes, Enter keeps them, Esc puts back what there was; the
  mouse drags a bar and clicks a box. They are saved and come back next time; the
  race's sounds take them from the next race. F1's music and effects volume act on
  top of these.

WHAT THE GAME WRITES
  Everything goes to port/userdata/ in this folder: roadrash.ini (options),
  registry (the game's own stored options), saves/ (the saved careers),
  last_run.log (messages of the last run). To move your progress to another
  copy, copy port/userdata.
  To update, unpack a newer release over this folder: it has none of these
  files in it, so your options, saves and mods stay.

MODS
  Press F7 in the game. What you change there is kept in
  port/userdata/mods.ini, a file that is made with the first change. To write
  it yourself, start with a copy of port/mods.ini.example (it lists the
  settings; MODS.md explains them). With no mods the game is the original.

IF SOMETHING GOES WRONG
  Read port/userdata/last_run.log.
  No sound: check the system volume, then Music and Effects volume in F1 (Options),
  then Restroom -> Sound Mix (a volume at 0 or a Mute box ticked).
  Small hitches while racing: set Race resolution to 640x480 in F1 (Options).
  The game's videos (logos, intro, race videos) play when you have them: a
  VIDEO/ folder next to ROADRASH.EXE. Without them the game skips them.
  The Steam edition has each video twice in that folder: an .AVI of 1996,
  which the program decodes itself, and a much sharper .mp4, which needs the
  ffmpeg program of your distribution. "Videos" in F1 (Options) chooses:
  standard (.AVI), high-res (.mp4) or high-res upscaled (a second set of
  .mp4: copy the folder VIDEO_UP/ too, 1 GB). Where a .mp4 cannot be played
  its .AVI plays, and Videos says why: "no ffmpeg", "no files" (not in
  VIDEO/ or VIDEO_UP/) or "failed". "Small videos" in the game's own options
  are always the .AVI.
  From the Steam edition (the 30th Anniversary release): copy
  RoadRash95.exe and the folders AUDIO, DATA, IMAGES, TEXT and VIDEO from
  the game's Steam folder into this folder, without renaming anything. The
  Steam edition has no ROADRASH.EXE: this program puts the parts of it
  that it needs together from RoadRash95.exe (the one of October 2026;
  after a Steam update of the game, get this program's newer release or
  copy ROADRASH.EXE of 1996 here).

LICENSES
  licenses/ has the licenses of the parts that are not the game: SDL2,
  TinySoundFont and the GeneralUser GS instruments (port/assets).
