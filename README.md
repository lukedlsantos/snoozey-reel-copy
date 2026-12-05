# snoozey reel copy

A Claude Code skill that copies the editing style of any video for your Reels.

Paste a video whose editing you love (a YouTube, Instagram or TikTok link, or a file). Claude reads it frame by frame like an
editor, writes down exactly what makes the style, then builds a brand new clip in that style: your words, their look.

## What you get

- **A style card.** One page with the colours (exact hex codes), the fonts, how things move on and off screen, how fast it cuts,
  where everything sits, and the editor's signature moves. Keep it as the recipe for that look.
- **An example clip.** 10 to 60 seconds of new words and graphics in that style, in the reference's colours or your brand's.
- **A green-screen version** on request, to lay over your talking footage in CapCut with a chroma key.

## What you need

- Claude Code (the Code tab in the Claude desktop app, or `claude` in a terminal).
- Node.js 22+, ffmpeg (with ffprobe) and yt-dlp. On a Mac: `brew install node ffmpeg yt-dlp`. Claude checks and walks you through it.

## Install

```bash
git clone --depth 1 https://github.com/lukedlsantos/snoozey-reel-copy ~/CODE/snoozey/reel-copy
ln -s ~/CODE/snoozey/reel-copy/.claude/skills/snoozey-reel-copy ~/.claude/skills/snoozey-reel-copy
node ~/.claude/skills/snoozey-reel-copy/kit/style.mjs check
```

The link keeps the installed skill in step with this repo: `git pull` updates it.

## Use

```
Copy this style: https://www.youtube.com/watch?v=...
```

Or drag a video file in and say "copy this style". Add "in my colours" for the brand look, or "for CapCut" for the green-screen
overlay. Give it 15 to 30 minutes. Want a tweak? Say it: "bigger text", "faster", "use my brand colours".

Projects land in `~/CODE/outputs/snoozey-social/reel-copy/<name>/`, never in this repo.

## How it works

1. **Brings the video in** and takes up to three minutes of it to study (the first minute by default).
2. **Reads it frame by frame** as sheets of stills: one a second first, then 12 a second through each move that matters, to time
   it exactly. It counts the cuts (softer changes too, for motion-graphics videos) and pulls the real colours.
3. **Writes the style card** with real numbers.
4. **Builds the clip** with [HyperFrames](https://github.com/heygen-com/hyperframes), checks uncropped stills against the
   original, and renders the MP4.

Nothing is uploaded anywhere. The clip never uses the original's footage, words, logos or people: it copies the style, not the
content.

## If something goes wrong

Tell Claude. A failed download usually means yt-dlp is out of date (`brew upgrade yt-dlp`); if it still fails, save the video and
drag the file in. The full check is `node style.mjs check`.

## Credits

Based on [claude-copy-style](https://github.com/jasonc00person/claude-copy-style) by Jason Cooperson (MIT). Rendering by
[HyperFrames](https://github.com/heygen-com/hyperframes) (Apache 2.0). Downloads by [yt-dlp](https://github.com/yt-dlp/yt-dlp).
Copy styles, not content.
