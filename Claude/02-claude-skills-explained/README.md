# Free Claude skill: YouTube video planner

From the video **Teach Claude Once, Get It Your Way Forever (Claude Skills)** on [AI BI Bro](https://www.youtube.com/@PowerBIBro) ▶️

Type one sentence ("Plan a video about Claude Projects") and get a full video plan, the same way every time:
- **5 titles**, each under 60 characters, each starting with the search phrase (it checks and fixes them itself)
- a **20-second hook** (problem, promise, free gift)
- a **chapter outline** with timestamps for a 10–12 minute video, one demo per chapter
- a **6-second animated title intro** as an HTML artifact, in your brand colors

Watch it being built from scratch in the video, then grab it here instead of rebuilding it.

## Install in 10 seconds
1. Download [`youtube-video.skill`](youtube-video.skill) (click the file, then the download button).
2. In the Claude app: sidebar → **Plugins** → **Add** → **Upload plugin**.
3. Drop in `youtube-video.skill`, check the preview (name + description), click **Upload**.
4. Open a new chat and type: `Plan a video about <your topic>`

Claude picks the skill up on its own (you'll see "Loaded skill youtube-video" in the steps). You can also call it directly with `/youtube-video`. It works in Claude Code too: type `/` in the Code tab.

Shown on the Pro plan, in the Claude desktop app (December 2026).

## What's inside
| File | What it does |
|---|---|
| [`youtube-video/SKILL.md`](youtube-video/SKILL.md) | The instructions: the 6 steps, in order. The `description` at the top tells Claude *when* to use it |
| [`youtube-video/references/brand.md`](youtube-video/references/brand.md) | Your colors and font, used for the animated intro |
| `youtube-video.skill` | The same two files, packaged for upload |

## Make it yours: edit `brand.md`
The intro uses AI BI Bro's colors by default. Change them to yours:

| Token | Default | Change to |
|---|---|---|
| Background | `#0F1B2D` (navy) | your background color |
| Accent | `#D97757` (terracotta) | your one highlight color |
| Text | `#FFFFFF` | your text color |
| Font | Inter Bold | your font (keep a system fallback) |

**Easiest way (no files):** after installing, open a chat and say:
```
Help me edit the "youtube-video" skill using skill-creator. In references/brand.md, set the background to #______, the accent to #______, the text to #______ and the font to ______.
```
Claude updates the skill and shows an **Update youtube-video** button. Click it and you're done.

**By hand:** edit `youtube-video/references/brand.md`, zip the `youtube-video` folder (the folder itself at the root of the zip), and upload it through Plugins → Add → Upload plugin. Choose **Replace** when Claude asks.

Other easy changes, same way: the video length in step 4 (10–12 minutes), the number of titles in step 2, or asking it to skip the animation.

## Safety: read before you install
Claude shows this warning on the upload page, and it's right: **only upload plugins you trust, because Anthropic doesn't control what they do.** A skill can include scripts, and a skill's instructions can tell Claude to do things you didn't ask for.

So before installing **any** skill (this one included):
1. Open every file and read it. This one is two plain-text Markdown files with no scripts; reading both takes about a minute.
2. Check there are no scripts or links you don't understand.
3. Prefer skills from sources you can check, like a public repo where you can see the files.

## More
- 🎬 The video: **Teach Claude Once, Get It Your Way Forever (Claude Skills)** on [AI BI Bro](https://www.youtube.com/@PowerBIBro)
- 🧭 Next: [Every Claude Feature Explained](https://youtu.be/BChqnZSojt8) (30+ Claude tools on one map), with its own free files in [`../01-every-claude-feature-explained`](../01-every-claude-feature-explained)
- 🔔 New Claude tutorial every Monday on [AI BI Bro](https://www.youtube.com/@PowerBIBro)

*Independent channel, not affiliated with Anthropic. Free to use and change for your own videos.*
