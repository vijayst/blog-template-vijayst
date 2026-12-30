---
slug: create-an-ai-generated-music-video-like-telosapien-s-working-as-intended
title: Create an AI‑Generated Music Video Like Telosapien’s "Working as Intended"
description: Step‑by‑step guide to replicating the viral AI music video with locked‑in characters, fast cuts, lip‑sync, and DIY tool stacks.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-24T18:25:14.880Z
updatedTime: 2026-12-24T18:26:36.534Z
chatId: 448bf966-2250-4fc5-8adc-3cf8ce188261
redirects: []
---
If you have seen Telosapien's viral AI music video ["Working as Intended"](https://www.youtube.com/watch?v=Z6_ENp_fO_Y), what stands out isn't just that the song and visuals are AI-generated—it's how cohesive it feels. One character sings directly to the camera across dozens of surreal scenes, her face and outfit stay locked from cut to cut, her lip-syncing tracks the vocals cleanly, and fast 1–3 second edits keep the pacing tight from start to finish.

Here is how a video like that is actually made, starting with the exact stack Telosapien credited and then a DIY version you can run with separate tools.

## What Makes This Format Work

Before picking tools, it helps to notice the four choices that make the video watchable instead of drifting into generic AI footage:

- **One locked-in character:** The singer has the same face, hairstyle, outfit, and distinctive small accessories (like hair clips and a headset mic) in almost every shot, which anchors the viewer even as the background changes wildly.
- **Short 1–3 second hard cuts:** Rapid cuts on the beat hide minor AI artifacts and give the video real pop-video energy.
- **Accurate vocal lip-sync:** The singer's mouth and expressions match the sung words rather than generic jaw movement.
- **Cinematic framing and karaoke subtitles:** Widescreen 2.39:1 letterbox bars and clean word-by-word highlighted lyrics pull the whole piece together.

## The Exact Stack Telosapien Used

According to the video's own credits, "Working as Intended" was built with four pieces:

1. **Lyrics — Claude:** They used Claude (Opus 5.5) to draft sharp, rhythmic lyrics with clear hooks and verse structure.
2. **Song and vocals — [Suno](https://suno.com/):** They generated the full synth-pop track and vocal performance in Suno (v6).
3. **Character reference — A curated reference image:** Rather than re-prompting a new face every scene, they started from a single curated character (the open character "Claudia" by anabology), chosen from generated variants so every scene pulls from the same visual identity.
4. **Video generation, lip-sync, and assembly — [SLOPCANNON](https://slop.cc/):** A hosted AI music-video workstation built specifically for this workflow. You upload your finished song, a character reference image, and a concept. It plans scenes against the song's vocal timestamps, generates lip-synced takes for each line, lets you choose the best takes, and assembles the finished video synced to your audio.

## The DIY Stack (Using Separate Tools)

If you want more manual control—or prefer using tools you already subscribe to—you can recreate the same look in four steps:

### 1. Write the lyrics and generate the track
Draft lyrics with an LLM (Claude, ChatGPT, or Grok) with short, punchy lines that are easy to visualize. Generate the song in [Suno](https://suno.com/) or [Udio](https://www.udio.com/) and download the final audio file.

### 2. Lock your character sheet
Generate 1–3 clean reference images of your singer using Midjourney, Flux, or ChatGPT/Gemini image generation. Give the character a memorable silhouette—distinctive hair, one consistent outfit, and one or two small accessories—so the video model has clear anchors to preserve across scenes.

### 3. Generate short lip-synced clips (1–3 seconds each)
Slice the vocal track into short phrases and feed your character reference plus each audio clip into an audio-driven video model that supports character references and singing lip-sync—such as **Kling**, **Seedance / OmniHuman**, **Runway**, or **Hedra**.

Keep each shot focused on one clear visual metaphor and one camera move (a slow push-in, an orbit, or a tracking shot). Generate a few takes per line and keep only the cleanest ones.

### 4. Edit on the beat and add karaoke lyrics
Bring the finished audio and selected clips into **CapCut** or **Premiere Pro**:
- Cut strictly on the beat using hard cuts (skip flashy transitions).
- Frame or crop to a 2.39:1 widescreen aspect ratio (or add top and bottom letterbox bars).
- Turn on auto-captions and style them as clean white bottom-center subtitles with word-by-word yellow highlighting synced to the vocals.

## Practical Tips That Make the Biggest Difference

- **Keep shots short:** 1–3 second cuts do more for perceived quality than any single prompt trick.
- **Map one visual metaphor per couplet:** Instead of asking the model for a complicated plot inside one clip, give each 2-second shot one bold image that plays off the lyric being sung.
- **Curate ruthlessly:** Even in "Working as Intended," the creator noted regenerating shots that had technical glitches. Expect to reject weak takes and only assemble the clean ones.
