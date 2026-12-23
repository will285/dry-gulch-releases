# Dry Gulch

**A real-time strategy game for Windows PC, set in a space western.**

Dry Gulch is a frontier world at the edge of settled space, in the middle of a mineral rush. Three peoples want the same
ore, glint. Send your workers for it, build a base, raise an army, and destroy every building the enemy has.

> **Version 0.1.0 is the first public version.** It is early and small: one map, one kind of soldier for each people, and
> matches against the computer. It is complete from the title screen to the last shot, and feedback is very welcome.

![A Sunscale army sets out from its base on the mesa](screenshots/enemy-base.png)

This repository only holds the downloads. The game's source code is private.

- [Download and run](#download-and-run)
- [The three peoples](#the-three-peoples)
- [What is in it](#what-is-in-it)
- [How to play](#how-to-play)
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
Windows also keeps the size of the game's window in the registry, under `HKEY_CURRENT_USER\Software\will285\Dry Gulch`.

## The three peoples

| | Workers | Soldiers | How they fight |
|---|---|---|---|
| **Homesteaders**, human settlers | Prospectors | Deputies, with rifles | They shoot from the longest range but are frail. Keep the enemy at a distance. |
| **Sunscale**, lizards of the black stone terraces | Scalehands | Sunspears, with javelins | The cheapest soldiers. They outrun Deputies and cost little to replace. |
| **Moldwarp**, moles of the earth mounds | Diggers | Claw Guards, claw to claw | The toughest and quickest soldiers, but they must reach the enemy to fight. |

![A Sunscale base, with its workers at the glint](screenshots/sunscale.png)

![A Moldwarp base in the opposite corner of the map](screenshots/moldwarp.png)

## What is in it

- Matches against the computer at three levels, Easy, Normal and Hard, and each side can be any of the
  three peoples. The computer plays by your rules: it gets no free glint and sees only what its own units and buildings see.
- One map, Twin Mesa, with fog of war and glint sites worth fighting over.
- Three game speeds, and a pause.
- Three save slots, an autosave, and **Continue** on the title screen.
- A replay of each of your last 20 finished matches, which you can watch from either side or with the whole map shown.
- Sound and music that follow the match, each with its own volume, and keys you can change.

![The title screen](screenshots/title.png)

## How to play

1. Right click a patch of **glint** with your workers selected. They gather it by themselves from then on.
2. Train more workers at your base. With the base selected, right click glint once and every new worker goes straight to
   it. Each unit needs room to live in, so build housing in time.
3. Build the soldiers' building and train soldiers. Attack-move (**A**, then click) makes them fight whatever they meet.
4. Glint sites run out. Build another base at a new one before yours does.
5. Destroy all of the enemy's buildings to win. The computer gives up sooner if it has no way back.

**How to Play** on the title screen has the rest.

## Controls

These are the controls the game starts with. You can change the keys under **Settings**, but not the mouse buttons or Shift.

| Action | Keys and mouse |
|---|---|
| Select | Left click, or drag a box; double click for all of that kind on the screen; Shift adds |
| Move, gather, attack, help build | Right click |
| Attack-move, hold, stop | A then click, H, S |
| Queue an order after the others | Hold Shift |
| Build housing, a base, the soldiers' building (with a worker) | B, T, M |
| Train a worker (base), a soldier (soldiers' building) | P, D |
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
matches before you change versions. Your settings carry over.

## Feedback

Found a bug or have an idea? Open an [issue](../../issues). It helps to say which version you have (it is on the title
screen), which people you played and what the computer's level was.

## Credits

Designed and made by will285, with Unity. The models, the map, the music and many of the sounds are made by the game's own
code. The other sounds are cut from recordings given to the public domain (CC0): the Free Firearm Sound Library by Ben
Jaszczak, Brian Nelson, Kevin Heras and Matthew Nanney, and packs by [Kenney](https://kenney.nl). The font is Liberation
Sans, under the SIL Open Font License. The full list is on the game's Credits page and in `Credits.txt` in the download.
