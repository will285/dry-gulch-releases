# Dry Gulch

**A real-time strategy game for Windows PC, set in a space western.**

Dry Gulch is a frontier world at the edge of settled space, in the middle of a mineral rush. Three peoples want the same
ore, glint. Send your workers for it, build a base, raise an army, and destroy every building the enemy has.

> **Version 0.2.0 is the latest.** It adds online play against a friend, three more maps, and two more kinds of fighter for
> each people. It is still early, and feedback is very welcome.

![A Sunscale army sets out from its base on the mesa](screenshots/enemy-base.png)

This repository only holds the downloads. The game's source code is private.

- [Download and run](#download-and-run)
- [The three peoples](#the-three-peoples)
- [What is in it](#what-is-in-it)
- [How to play](#how-to-play)
- [Playing online](#playing-online)
- [Controls](#controls)
- [Saves and settings](#saves-and-settings)
- [Feedback](#feedback)
- [Credits](#credits)

## Download and run

1. Open the [latest release](../../releases/latest) and download `DryGulch-<version>-win64.zip` under **Assets**.
2. Right-click the zip and choose **Extract All...**. Don't run the game from inside the zip.
3. In the extracted folder, open `DryGulch-<version>` and run `DryGulch.exe`.

**Windows SmartScreen warning.** The game isn't signed, so the first time you run it Windows may say "Windows protected
your PC". Click **More info**, then **Run anyway**.

**Needs:** Windows 10 or 11, 64-bit, and a graphics card that supports DirectX 12. It has been tried on one fast PC
only, so if it runs badly on yours, lower the quality under **Settings** and please say so in an [issue](../../issues).

To remove the game, delete its folder, and [the folder with your saves](#saves-and-settings) if you don't want them.
Windows also keeps the size of the game's window, and the player number for online play, in the registry, under `HKEY_CURRENT_USER\Software\will285\Dry Gulch`.

## The three peoples

| | Workers | First soldier | Second soldier | Heavy unit |
|---|---|---|---|---|
| **Homesteaders**, human settlers | Prospectors | **Deputy:** a rifle with a long reach, but frail | **Dynamiter:** blasts a crowd, and does double damage to buildings | **Iron Mule:** an armoured walker that fires five shots a second |
| **Sunscale**, lizards of the black stone terraces | Scalehands | **Sunspear:** quick and cheap, with short-range javelins | **Mirrorbearer:** a beam that burns hotter the longer it stays on one target | **Shieldback:** a huge beast whose club hits all around |
| **Moldwarp**, moles of the earth mounds | Diggers | **Claw Guard:** tough and quick, but must reach its enemy | **Sporecaster:** spores that slow whatever they hit | **Delver:** goes under the ground, where nothing can hit it, and wrecks buildings |

![A Sunscale base, with its workers at the glint](screenshots/sunscale.png)

![A Moldwarp base in the opposite corner of the map](screenshots/moldwarp.png)

## What is in it

- Matches against a friend [online](#playing-online), with a code to meet by.
- Matches against the computer at three levels, Easy, Normal and Hard, and each side can be any of the
  three peoples. The computer plays by your rules: it gets no free glint and sees only what its own units and buildings see.
- Four maps, with fog of war and glint sites worth fighting over:
  - **Twin Mesa:** each base stands on a mesa with one ramp to hold, and three lanes lead across to the other.
  - **Alkali Flat:** a small, open salt pan with no high ground, where the fighting starts early.
  - **Rattlesnake Pass:** each base stands on a plateau behind a ridge with three passes.
  - **High Lonesome:** one big hill between the bases, with the rich glint on top and four ramps to guard.
- Three game speeds, and a pause (online the host picks the speed).
- Three save slots, an autosave, and **Continue** on the title screen.
- A replay of each of your last 20 finished matches, which you can watch from either side or with the whole map shown.
- Sound and music that follow the match, each with its own volume, and keys you can change.

![The title screen](screenshots/title.png)

## How to play

1. Right click a patch of **glint** with your workers selected. They gather it by themselves from then on.
2. Train more workers at your base. With the base selected, right click glint once and every new worker goes straight to
   it. Each unit needs room to live in, so build housing in time.
3. Build the soldiers' building and train soldiers. With it finished you can also build the heavy building. Attack-move (**A**, then click) makes them fight whatever they meet.
4. Glint sites run out. Build another base at a new one before yours does.
5. Destroy all of the enemy's buildings to win. The computer gives up sooner if it has no way back.

**How to Play** on the title screen has the rest.

## Playing online

Both players need an internet connection and the same version of the game. You do not need an account, and nothing has to be set
up on your router.

1. Press **Play Online** and type a name. The other player sees it.
2. One of you presses **Host** and passes on the code that the lobby shows. The other types the code and presses **Join**.
3. Choose your people and press **Ready**. The host starts the match.

If a connection is lost, the match stops for both and waits up to 120 seconds for that player to come back; whoever is not back
by then has lost. If the game crashes, start it again and choose **Rejoin** on the title screen while there is time left. Leaving the match or closing
the window gives it up.

**What is sent.** Only opening Play Online connects to anything. Online play goes through Unity's online services, which bring the
two players together and pass the messages between them. They get a player number made for your copy of the game, the name you
typed and what you chose in the lobby, the messages of the match (encrypted on the way) and, like any service on the internet, the
address of your connection. The other player sees your name and choices, but not that address.

## Controls

These are the controls the game starts with. You can change the keys under **Settings**, but not the mouse buttons or Shift.

| Action | Keys and mouse |
|---|---|
| Select | Left click, or drag a box; double click for all of that kind on the screen; Shift adds |
| Move, gather, attack, help build | Right click |
| Attack-move, hold, stop | A then click, H, S |
| Queue an order after the others | Hold Shift |
| Build housing, a base, the soldiers' building, the heavy building (with a worker) | B, T, M, W |
| Train a worker (base) | P |
| Train the first soldier, the second soldier (soldiers' building) | D, E |
| Train a heavy unit (heavy building) | R |
| Go under the ground, or come up (Delver) | U |
| Cancel training or a building | X |
| Save a group, select it | Ctrl + 1 to 9, then 1 to 9 |
| Next idle worker, all soldiers | F1, F2 |
| Move the camera | Arrow keys, the edge of the screen, or drag with the middle button; the wheel zooms |
| Look at the latest alert | Space |
| Show every health bar | Hold Alt |
| Pause, menu | Pause, Esc |

## Saves and settings

They are kept in `%USERPROFILE%\AppData\LocalLow\will285\Dry Gulch`.

**Saves and replays belong to the version that made them.** A newer version of the game will not open them, so finish your
matches before you change versions. Your settings carry over. A new
match against the computer also writes over the autosave of an older version.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). It helps to say which version you have (it is on the title
screen), which people you played and what the computer's level was.

## Credits

Designed and made by will285, with Unity. The models, the map, the music and many of the sounds are made by the game's own
code. The other sounds are cut from recordings given to the public domain (CC0): the Free Firearm Sound Library by Ben
Jaszczak, Brian Nelson, Kevin Heras and Matthew Nanney, and packs by [Kenney](https://kenney.nl). The font is Liberation
Sans, under the SIL Open Font License. The full list is on the game's Credits page and in `Credits.txt` in the download.
