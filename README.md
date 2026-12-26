# My EvoStudio library

A library of robots, playfields, missions and maps for [EvoStudio](https://evo-studio-browser-ide.replit.app/).
Anyone using EvoStudio can add it under **📚 Library › Add library** by typing this repo's name (`owner/repo`) or
pasting its link, and import what they want into their browser.

## Make your own library

1. On GitHub, press **Use this template › Create a new repository**. Keep it **public**: EvoStudio reads it without
   signing in, so a private repo cannot be added.
2. Change `name`, `about` and `author` at the top of `evostudio.json`, and delete `missions/example.mission.json`.
3. Add your files (below), either by uploading them on github.com (**Add file › Upload files**) or straight from
   EvoStudio with **Publish…** in the Mission Builder or **Publish to my library…** in the Library.
4. Under **Settings › Actions › General › Workflow permissions**, choose **Read and write permissions**, so the
   workflow can keep `evostudio.json` up to date after each upload.

Changes reach everyone who added your library within about 5 minutes. Only people with write access to this repo
can publish to it.

### Publishing from EvoStudio

**Publish…** needs a GitHub token, kept only in that browser. Make one at
[github.com › Settings › Developer settings › Fine-grained tokens](https://github.com/settings/personal-access-tokens/new):
choose **Only select repositories** and this repo, and under **Repository permissions** give **Contents: Read and
write**. Nothing else is needed.

## Files

EvoStudio finds files by their name, in any folder:

| File | What it is | Made with |
| --- | --- | --- |
| `*.mission.json` | A mat, props, the robot's start and objectives | Mission Builder › Export… |
| `*.playfield.json` | A mat and props, without objectives | Simulator › Playfield… › Export playfield… |
| `*.robot.json` | A robot: model, drive, ports and sensors | Robot setup › Export robot… |
| `*.map.json` | A mat: `{ "evostudioMap": 1, "id", "name", "about", "w", "h", "image", "start", "boxes", "ramps" }`, see below | |

Every file may have an `info` object, which EvoStudio shows in the Library and when choosing a mission:

```json
"info": { "name": "Push to red", "level": "Easy", "group": "Basic", "about": "What the robot has to do", "author": "Your name" }
```

`level` is `Easy`, `Medium` or `Hard`. `group` is the header the item is listed under when someone chooses it in the
simulator: for missions, for example `Basic`, `Intermediate` or `Advanced`; any words up to 40 characters work. A robot's `info` can also say which hardware it is for (`"hw": "spike"`,
`"ev3"` or `"evo"`) and the robot type its ports were set up for (`"target"`, such as `"spike"` or `"ev3-pb"`), so
it is offered only for that hardware.

A mission or playfield is for one of EvoStudio's mats (`"mat": "tribalstudioz-basic"`, `"wro2026-junior"`, …), or
carries its own map in `"map"`.

### Maps

`w` and `h` are the mat's size in cm. `image` is the picture's file name beside the map file (`"my-mat.jpg"`,
JPEG, PNG or WebP, about 1 pixel per mm), or the picture itself as a data URL. `id` (lowercase letters, digits and
`-`) is how missions and playfields name the map in `"mat"`. `start` is where the robot starts,
`{ "x", "y", "heading" }` in cm from the bottom-left corner, heading 0 facing up the mat. `boxes` are solid walls,
`[{ "x", "y", "w", "h", "height" }]` in cm. `ramps` (optional) are sloping ground, `[{ "x", "y", "w", "h", "height", "from" }]`
in cm: the footprint, the height of the top end, and the side where it starts level with the mat (`"left"`, `"right"`,
`"bottom"` or `"top"`), so it rises towards the opposite side (add `"run"` for a slope shorter than the ramp, the rest being
flat on top). The top end is a vertical face. Robots drive up a ramp and balls roll down it. `group` is the header the map is listed under when choosing a map in the
simulator, such as `"WRO"`, `"FLL"` or `"Practice"`. The maps in
[EvoStudio-Library](https://github.com/ljk1331ljk/EvoStudio-Library/tree/main/maps) are examples.

### evostudio.json

The list of everything in the library, so EvoStudio does not have to search the repo (GitHub allows only 60 searches
an hour from one network). The workflow in `.github/workflows` rebuilds it on every push; you can also run
`node scripts/build-index.mjs` yourself. Without it EvoStudio still finds the files, by searching the repo.

To put the headers (`group`) in your own order, add a `groups` list at the top of `evostudio.json`; the script keeps it:

```json
"groups": ["Practice", "WRO", "FLL", "Basic", "Intermediate", "Advanced"]
```

Headers that are not in the list come after the listed ones.

Library files are data only. EvoStudio checks each file before storing it and never runs anything from a library.
