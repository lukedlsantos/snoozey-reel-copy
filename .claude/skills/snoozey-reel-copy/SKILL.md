---
name: snoozey-reel-copy
description: "Copies the editing style of a reference video (a YouTube, Instagram or TikTok link, or a video file) for Luke's Reels: studies up to three minutes of it frame by frame, writes a one-page style card (palette, type, motion, rhythm, layout, signature moves), then builds and renders a short original example (up to a minute) in that style with HyperFrames, in the reference's look or in the snoozey brand's colours and fonts, and can render it as a green-screen overlay for CapCut. Use when Luke pastes a video and says copy this style, steal this style, snoozey reel copy, make something that looks like this, I want my Reels to look like this, or make me an intro or title card like this one. It makes graphics, not edits: cutting, captioning and sound on his own footage belong to capcut-editing, which can take the style card."
---

# snoozey reel copy

Luke gives you a video whose editing he loves. You study it like an editor would, write down what makes the style, and
prove you got it by making a short, brand new clip in that style. He gets:

1. **`style-card.md`**: one page that names the style: colours, fonts, how things move, how fast it cuts, where things sit, and
   its signature moves. It's the recipe he keeps and reuses.
2. **`renders/example.mp4`**: an original clip (10 to 60 seconds), new words and new graphics, built in that style.
3. **On request, `renders/example-green.mp4`**: the same graphics alone on pure green, to lay over his talking footage in CapCut
   with a chroma key.

**How to talk to Luke:** short sentences, common words, one idea per sentence. Say what you're doing in one line ("Reading the
video frame by frame now"), do it, show the result. The tools print a lot of technical output; don't pass it on.

`SKILL_DIR` below means the folder this file is in. The tool is `SKILL_DIR/kit/style.mjs`.

## What it does, and what goes elsewhere

It copies a look and builds graphics in it: hooks, title cards, number reveals, lists, intros. It does not cut, caption, colour
or add sound to his own videos. When he wants that, hand over to the `capcut-editing` skill: it can build motion graphics from an
approved storyboard, and the style card here is the brief for that storyboard. The script itself (hook, words) comes from
`snoozey-reel`.

## Step 1: is this computer ready? (once per computer)

```bash
node SKILL_DIR/kit/style.mjs check
```

Every line should be ✅ (yt-dlp can be ⚠️ if he only uses files). For a ❌ or an out-of-date yt-dlp, do what its arrow says, then
check again until it says "All set". On a new computer with tools missing, follow [setup.md](setup.md), one step at a time; ask
before installing anything. If only the render browser is missing, `node SKILL_DIR/kit/style.mjs check --fix` downloads it once
(about 200 MB).

HyperFrames is pinned to the version this kit was tested on (0.9.40). If anything says a newer version is available, ignore it.

## Step 2: the reference, and what the clip is about

1. **The reference.** A link (YouTube, Instagram, TikTok) or a file he drags in. If a download fails, the tool says to update
   yt-dlp first (`brew upgrade yt-dlp`). Still failing (Instagram and TikTok sometimes block it): ask him to save the video and drag
   the file in. Don't drive his Chrome to get it.
2. **Which part.** The kit studies up to 3 minutes. Default: the first minute (the hook is the most edited part). If he says "the
   part at 2:10", start there with `--from`. Longer than a minute costs more stills to read: only when he asks.
3. **What the clip is about.** Ask once: "What should it be about? A line you'd say, a topic, or should I pick?" If he doesn't care,
   pick one of the problems in the active brand's `~/.claude/snoozey-social/brands/<active>/brand.md` (or a neutral website topic)
   and say which. Never use the reference's own topic, script, names or numbers.
4. **Which colours.** The reference's look (default), or snoozey's ("in my colours", "on brand"): then use `--brand` in Step 5.
5. **Make a project** in the brand's outputs folder, named after the reference in a few words (`saas-kinetic`, `podcast-clip`):
   ```bash
   node SKILL_DIR/kit/style.mjs init ~/CODE/outputs/snoozey-social/reel-copy/<style-name>
   cd ~/CODE/outputs/snoozey-social/reel-copy/<style-name>
   node style.mjs reference "<link or file>" [--from 2:10] [--seconds 60]
   ```
   Every command after this runs inside that folder. A mistyped option stops with the options it takes.

## Step 3: study it like an editor

You can't watch video, so you read it as stills. Go wide first, then close. Stills are the biggest cost here: read every tile
once, then only the bursts you need. Every time the tools print is seconds into the studied stretch: when it started with
`--from`, add that start before you tell Luke a moment ("at 0:34 in the video").

```bash
node style.mjs cuts
node style.mjs sheet
node style.mjs colors
```

1. **Read every sheet**, every tile (time order, left to right, top to bottom; the terminal says which seconds each sheet covers).
   Write down in plain words what happens: what's on screen, when it changes, what keeps coming back. `cuts` gives the pace; when
   it finds almost no hard cuts it counts softer changes by itself and says so.
2. **Pick the signature moves: three at most.** The things a viewer would recognise this editor by (a zoom that slams in, a
   number that counts up on a blue card, captions that pop word by word, words that blur in, a flash between shots).
3. **Get close on each one.** A burst through its entrance and exit, then full-size frames of it settled:
   ```bash
   node style.mjs sheet --from 3 --to 4.5 --fps 12
   node style.mjs frames --at 3.9
   ```
   From the burst: how long it takes to arrive, in seconds (at 12 fps each tile is 1/12 s, so 10 tiles is 0.83 s), whether it eases
   out, bounces, slides or pops, and how it leaves. From the frame: the type (heavy or light, rounded or sharp, caps or not,
   tracking), sizes as a share of the frame height, margins, corner radius, shadow, glow, texture.
4. **Colours** come from `study/colors.json`, read against the sheets: footage (skin, a room) counts too, so name which hex is the
   background, the type, the accent. The small bold colours are often the accent.
5. **Fonts:** you can't know the exact font from a still. Name what it looks like and pick the closest of the fonts the example can
   use by name: Inter, Montserrat, Outfit, Nunito, Oswald, League Gothic, Archivo Black, Space Mono, IBM Plex Mono, JetBrains Mono,
   EB Garamond, Playfair Display, Source Code Pro, Roboto, Open Sans, Lato, Poppins. Say it's a close match, not the original.
   With `--brand`, the brand's own fonts are used instead.

## Step 4: write the style card

Fill in `style-card.md` in the project (`init` put a blank copy of [style-card.md](style-card.md) there). Real numbers where you measured them (hex
codes, seconds, shares of the frame, cuts a minute), plain words everywhere else. One page: if a section has nothing real in it,
say so in one line. Show Luke the key lines before you build ("Here's what I found: ..."), then keep going without waiting.

## Step 5: build the example

```bash
node style.mjs example --seconds 15            # in the reference's look
node style.mjs example --seconds 15 --brand    # in the active snoozey brand's colours and fonts (or --brand <slug>)
```

It writes `example/index.html`, shaped like the reference (landscape 1920 x 1080, vertical 1080 x 1920 or square), already
rendering as a plain sample. With `--brand`, a `<style id="brand">` block sets `--bg`, `--ink`, `--accent`, `--muted`, `--card`,
`--card-ink`, `--head` and `--body` from the brand: keep using those variables so the brand wins, and copy the motion, rhythm and
layout from the card. Rewrite it in the style:

- **Two or three graphics, each one a signature move**, on new words about the topic from Step 2.
- **New content only.** Different words, numbers and number of items, so the layout has to work for real. Nothing from the
  reference: no frames, screenshots, logos, people, footage or lines from its script.
- **On-screen words** go through `snoozey-polish` first, and the brand's never-name check
  (`python3 ~/.claude/skills/snoozey-setup/brand.py check <file>`). Company copy never carries his full name or city.
- **Where the reference shows a person,** keep the stand-in panel ("YOU, TALKING HERE"), restyled to fit.
- **The look is the card's look:** palette as CSS variables, the fonts, sizes in `var(--u)` units (one unit is 1/1080 of the frame
  height, so a landscape frame is 1920 units wide and a vertical one only about 607), the measured timings in seconds, and the eases.
- **A number that counts up:** the template's `count()` helper does it.
- **Background layers** (the stand-in, gradients, glow blobs, textures) get class `bg` on their `.clip`, so the green-screen
  version can hide them.
- Keep the rules at the top of the template (every timed element is a `.clip` with `data-start` and `data-duration`, animate a child
  of the clip, no CSS transform on what GSAP moves, no randomness or timers). The root's `data-duration` is the length.

Then look before you render. Stills cost nothing to make:

```bash
node style.mjs snap
```

Open `renders/snaps/contact-sheet.jpg` (full, uncropped frames) next to a reference sheet. Same palette, type feel, air and kind of
motion? Anything cut off, overlapping or unreadable? Would someone who knows the reference say the same editor made it, while it's
clearly not a copy? Fix the HTML and snap again. `--at 2.1,2.4` takes stills at chosen seconds (use it on entrances). If `snap`
lists lint problems, fix those first.

**One move has to match closely?** For a signature move where timing is the whole point (a title reveal, a number pop, a
transition), hand that one move to the `reanimate` skill before rendering. Give it the reference file and the seconds, and
`example/index.html` as the target: "reanimate 0:03 to 0:05 of downloads/ref.mp4 into example/index.html, motion only". It
measures the reference frame by frame, rebuilds the move and keeps comparing until the timing and easing match, usually in 2 to
5 rounds.

- **Motion only, always.** Its default ("moves the same") copies timing, order, easing and distance, not the look. Never ask it
  for "match it exactly" on someone else's video: the words, colours and fonts stay ours.
- **Keep the HyperFrames rules** on what it writes: GSAP on a child of a `.clip`, `data-start` and `data-duration` set, no
  `requestAnimationFrame`, timers or randomness. Convert anything it writes another way, then run `node style.mjs snap` again.
- Its working files go in `.reanimate/` inside the project; leave them out of anything handed to Luke.
- First use on a computer needs Bun (`brew install bun`), then `bash ~/.claude/skills/reanimate/scripts/setup.sh`, which
  downloads about 250 MB once.

```bash
node style.mjs render
```

Three renders per project: the first shows what's wrong, the second fixes it, the third is the one. A fourth needs `--more "why"`.
Each render is a new file (`example.mp4`, `example-2.mp4`, ...).

**For CapCut**, when he wants to lay it over his footage:

```bash
node style.mjs snap --green      # check the graphics read on green first
node style.mjs render --green    # renders/example-green.mp4, outside the render budget
```

Then tell him: put it on its own track above the footage, Cutout > Chroma key, pick the green. Soft glows, blurs and see-through fills
key badly on green (a card at 88 % opacity turns green-tinted): make fills solid and drop the glow for the green version.

## Step 6: hand it over

Tell Luke, in a few short lines:

- where the example is (the full path to the newest render) and where the style card is
- the style in one sentence, and the two or three moves you rebuilt
- anything you couldn't copy and why (a 3D shot, real footage, a font you could only match closely)
- one next step: the green overlay for CapCut, a brand-colour version, or handing the style card to `capcut-editing`

Embed the newest render and the contact sheet in the reply with Markdown image syntax and absolute paths, so he sees them.

## When something goes wrong

- **The download fails:** update yt-dlp (`brew upgrade yt-dlp`) and try again. Still failing: he saves the video (his phone's screen
  recorder works) and drags the file in.
- **The sheets look black or empty at the start:** the video opens on black. Study from a later point with `--from`.
- **`cuts` finds almost nothing but the sheets clearly change:** trust the sheets; `--threshold 0.1` catches even softer changes.
- **The snapshot shows a black frame or nothing moves:** open `example/index.html` in headless Chrome and read the console.
- **A render fails on the first try:** run `node style.mjs check` (the render browser may be missing) and try again. Fails twice:
  tell him what the error says, in plain words.
- **A font won't show:** only the listed fonts work by name. Pick the closest, or put a free font file (Google Fonts) in
  `example/assets/fonts/` with an `@font-face` for it.

## Credits

Based on claude-copy-style by Jason Cooperson (MIT). Rendering by HyperFrames (Apache 2.0). Downloads by yt-dlp.
