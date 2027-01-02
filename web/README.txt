ROAD RASH (the port) - web browser

This folder is the program only (index.html, index.js, index.wasm). It needs
the original game's files as ONE file, index.data, which is not in it.

1. ADD THE GAME FILES
  Copy index.data into this folder, next to index.html. In the release it is
  ready in 3-game-files/for-web/. Without it the page says "index.data (the
  game files) is missing".

  To make index.data again from a Windows or Linux game folder that already
  has the game files in it:
      python3 pack_game_files.py <that folder>

2. START
  A browser does not run the game from a file on disk (file://): the folder
  must come from a web server.

  On your own computer, with Python 3:
      python3 serve.py          (Windows: py serve.py)
  then open http://localhost:8765/ in Chrome, Edge or Firefox.

  On the internet: upload the four files (index.html, index.js, index.wasm,
  index.data) to any static web host, in one folder. Nothing runs on the
  server. index.data is about 77 MB and the browser downloads it before the
  game starts.

  Click the picture once so the game gets the keyboard and may play sound.

  Tested: a scripted race in Chrome without a window. Not yet played in a
  visible browser, or in Edge or Firefox.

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

  In the browser F11 is the browser's own fullscreen.

WHAT IS DIFFERENT IN THE BROWSER
  Nothing is saved: options and the career start fresh on every page load.
  Mods: press F7 in the game. They can also be given in the address, for example
      http://localhost:8765/?RR_MODS=racer_count%3D6
  (MODS.md of the Windows and Linux folders lists the mods).
  The game's videos (logos, intro) do not play.

LICENSES
  licenses/ has the licenses of the parts that are not the game: SDL2,
  TinySoundFont, the GeneralUser GS instruments and Emscripten.
