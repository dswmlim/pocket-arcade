# Pocket Arcade

3 original games in the old arcade style, written in plain HTML5 canvas and JavaScript. There is no build step, no framework and no dependency to install. Each game is one HTML file.

The games are original work: own names, characters, art, levels and sound. They borrow the genres of the early 1980s arcade (maze chase, formation shooter and ladder climber), not anyone's characters or artwork.

## The games

### Crumb Patrol (maze chase)

You are a cleaning robot on the night shift. Vacuum every crumb on the office floor while the cats try to sit on you.

1. Clear every crumb to finish the floor. Each floor is faster than the last, and a 4th cat joins from floor 3.
2. Catnip (the green leaves) sends every cat to sleep for a few seconds. The green bar under the score shows how long is left.
3. Drive into a sleeping cat to scoop it up. It scores 200, then 400, 800 and 1600 for each further cat on the same catnip. The cat wakes in its bed in the middle of the floor, flashes for 2.5 seconds while it is still harmless, then hunts again even if the others are still asleep.
4. A coffee cup appears now and then and is worth 300 points.
5. An awake cat that touches you costs a life. You have 3.

Scoring: crumb 10, catnip 50, sleeping cat 200 to 1600, coffee 300, floor cleared 500.

Controls: arrow keys or WASD to move, P to pause, M to mute, Enter to start. On a phone or tablet, swipe in the direction you want to go.

Turns are assisted. Press a turn slightly early and the robot cuts the corner; press it slightly late and it still takes the junction it has just passed. Press the opposite direction to reverse on the spot.

### Reef Guard (formation shooter)

You pilot a small submersible under a shoal of jellyfish, pufferfish and squid. They hold formation, spit ink, then peel off and dive at you.

1. Pop the whole shoal to clear the wave. Each wave dives more often and fires faster.
2. A creature hit while diving scores double.
3. Divers sometimes drop a pearl. Each pearl adds 1 bubble to every volley, up to 5, and the volley fans out as it grows. Pearls are permanent: they are kept when a life is lost and only a new game resets them. The row of dots under the score shows how many you hold.
4. Ink or a collision costs a life. You have 3, and a short grace period after each loss.

Scoring: jellyfish 50, pufferfish 80, squid 100, pearl 150 (500 once you hold all 5), wave cleared 250 times the wave number.

Controls: left and right arrows (or A and D) to move, Space to fire (hold it down), P to pause, M to mute, Enter to start. On a phone or tablet, hold a finger on the game: the submersible follows it and fires on its own.

### Belfry (ladder climber)

The clockwork at the top of the tower has shaken loose and is shedding cogs. You are the bell-ringer. Climb the beams and ladders and ring the bell.

1. Reach the bell platform at the top to clear the stage. There are 3 tower layouts, and they repeat with faster and more frequent cogs.
2. Cogs roll along each beam, drop off the end to the beam below and sometimes rattle down a ladder instead. Red cogs take ladders most of the time and turn towards you.
3. Jump a rolling cog cleanly for 100 points. You cannot steer in the air: the jump keeps the sideways speed you had at take-off.
4. The wrench lasts 8 seconds and smashes any cog you touch for 300. You cannot climb while holding it.
5. The bonus starts at 5000 and drops by 100 every 1.5 seconds. Whatever is left is added when the bell rings.
6. Lost property on the beams (watch, key, candle) is worth 300, 500 and 800.
7. A cog costs a life, and so does falling a full storey. You have 3.

Controls: left and right arrows (or A and D) to walk, up and down arrows (or W and S) to climb, Space to jump, P to pause, M to mute, Enter to start. On a phone or tablet, buttons appear under the game.

All 3 games keep your best score in the browser's local storage, so it stays on that device.

## Play it on your own machine

Open `index.html` in any current browser and pick a game. Double-clicking the file is enough; no web server is needed.

## Publish it to GitHub

You need a free GitHub account. Either route below takes about 5 minutes.

### Route 1: in the browser, no tools

1. Sign in at https://github.com and choose New repository. Name it `pocket-arcade`, set it to Public and create it without a README (this one will be uploaded).
2. On the empty repository page, choose "uploading an existing file".
3. Drag in everything inside this folder: `index.html`, `README.md`, `LICENSE`, and the `crumb-patrol`, `reef-guard` and `belfry` folders. Drag the contents, not the outer folder, so that `index.html` sits at the top level of the repository.
4. Choose Commit changes.

### Route 2: from PowerShell, with Git and the GitHub CLI

This assumes Git and the GitHub CLI (`gh`) are installed and the folder was unzipped to Downloads. Run these one line at a time:

```powershell
cd $HOME\Downloads\pocket-arcade
gh auth login
git init -b main
git add .
git commit -m "Pocket Arcade: Crumb Patrol, Reef Guard and Belfry"
gh repo create pocket-arcade --public --source . --push
```

## Make it playable online with GitHub Pages

1. In the repository, open Settings, then Pages.
2. Under "Build and deployment", set Source to "Deploy from a branch".
3. Pick the `main` branch and the `/ (root)` folder, then Save.
4. Wait a minute or two and refresh. GitHub shows the public address at the top of the same Pages screen. That link opens the arcade menu, and it works on phones.

GitHub Pages on a free account needs the repository to be public.

## Files

```
index.html               arcade menu
crumb-patrol/index.html  Crumb Patrol, complete in one file
reef-guard/index.html    Reef Guard, complete in one file
belfry/index.html        Belfry, complete in one file
LICENSE                  MIT licence
README.md                this file
```

## Change the games

Everything sits near the top of each game file.

In `crumb-patrol/index.html`, the maze is the `HALF` array. It holds the left half of the floor and the right half is mirrored from it: `#` is a desk, `.` a crumb, `o` catnip. Keep every row 10 characters long and keep the outer border solid. Cat speed and how doggedly each cat hunts are set in `placeActors`. The turn assist is the pair `LATE_TURN` and `EARLY_TURN`: raise `LATE_TURN` or lower `EARLY_TURN` for more forgiving turns.

In `reef-guard/index.html`, the shoal size is `COLS` and `ROWS`, the points are in `KINDS`, the shot cap is `MAX_GUNS`, and the dive and ink timings are in `update` next to `diveTimer` and `inkTimer`.

In `belfry/index.html`, the 3 towers are the `STAGES` array: beam segments per floor, ladders as `[x, lower floor]`, the wrench and the lost property. A ladder must stand on a beam at both ends. Walking, climbing and jump strength are the constants on the line that starts `const WALK`.

Sound is generated in the browser with the Web Audio API, so there are no audio or image files to manage.

## Licence

MIT. See `LICENSE`.
