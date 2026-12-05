---
name: "youtube-video"
description: "Use when asked to plan, outline or script a YouTube video. Produces 5 titles, a 20-second hook, a timestamped chapter outline, and a 6-second animated title intro."
---

# YouTube video planner

Use this whenever the user asks to plan, outline or script a YouTube video. Follow the steps in order. Do the work in one pass and present the result once, after step 6.

## 1. Ask nothing

Do not ask clarifying questions. Infer the topic from the request. Assume the viewer is a complete beginner: no jargon without a one-line explanation, no assumed prior setup. Identify the main search phrase, meaning the 2 to 5 words a beginner would type into YouTube to find this video (for example "power bi dax measures"). Use that exact phrase in every title.

## 2. Titles

Write 5 titles.
- Each is under 60 characters, counting spaces and punctuation.
- Each starts with the main search phrase, word for word, as the first words of the title.
- Vary the angle after the phrase: speed, mistake to avoid, step-by-step, result, beginner framing.
- No clickbait the video cannot deliver.

Then state which one you would pick, with one sentence of reasoning (clarity, curiosity, search match).

## 3. Hook (20 seconds, about 50 spoken words)

Write it as spoken script, in three beats:
1. Problem: call out the beginner's specific pain in their own words.
2. Promise: say exactly what they will be able to do by the end of the video.
3. Free gift: say what they get for free (template, cheat sheet, sample file, checklist) and where to find it, for example the description.

No channel intro, no "welcome back", no logo sting before the hook.

## 4. Chapter outline (10 to 12 minutes)

- Start with 0:00 Hook (0:00 to 0:20).
- Then 6 to 8 chapters, each with a start timestamp (m:ss), a short chapter title, and exactly one demo: name what is shown on screen and the one thing the viewer will have done or seen by the end of it.
- Order chapters from simplest to hardest so a beginner is never lost.
- End with a short recap and call to action chapter, which counts as the last chapter and still has one demo or quick walkthrough of the free resource.
- Total runtime lands between 10:00 and 12:00. Timestamps must be increasing and add up.
- Chapter titles are usable as YouTube chapter labels (short, plain).

## 5. Animated title intro (HTML artifact)

Build a 6-second animated title intro as a single self-contained HTML file and publish it as an artifact. Check the artifact guide and types first; this is a hand-built page, not a typed artifact.

Before building, read `references/brand.md` and use its colors and font for everything in the intro. They are fixed brand values, so they override any color or font suggestion elsewhere in this step.

Spec:
- 16:9 stage that scales to the viewport, filled with the brand background color.
- The chosen video title (the one picked in step 2, after step 6 fixes) animates in word by word: each word fades and rises into place, staggered about 0.35 to 0.45 s apart, finished by about 4 s, then holds until 6 s.
- One accent color only (the brand accent) plus the brand text color. Use the accent on the main search phrase words and on a thin underline bar that draws in under the title. No other hues, no gradients between hues.
- Set all text in the brand font (Inter Bold).
- Pure HTML and CSS animation, with a small script only to wrap words in spans and to power a Replay button. No external libraries or font downloads; reference Inter by name with the system-font fallback stack from brand.md.
- Total timeline is 6 seconds. Plays once on load; a small Replay button restarts it.
- Respect prefers-reduced-motion by showing the full title immediately.
- Handle long titles: text wraps and scales so a 60-character title fits the stage.

After publishing, give a one-line description and do not repeat the link.

## 6. Verify and fix (last step, before presenting)

Run this check explicitly on the final title list:
- Does every title begin with the exact main search phrase as its first words? Compare character by character.
- Is every title under 60 characters? Count them.

Rewrite any title that fails and recheck. If the title you picked changed, update the animation to match and republish it. Only then write the response.

## Output format

Present in this order:
1. Titles (5, with character counts and the pick)
2. Hook
3. Chapters with timestamps
4. The animation (artifact, one-line summary)

Keep commentary minimal. Do not narrate the steps or mention the verification beyond a brief note if a title was corrected.