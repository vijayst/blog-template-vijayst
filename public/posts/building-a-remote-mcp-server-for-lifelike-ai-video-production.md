---
slug: building-a-remote-mcp-server-for-lifelike-ai-video-production
title: Building a Remote MCP Server for Lifelike AI Video Production
description: Learn how to design a unified MCP server, async job queue, and storage to script, voice, and render AI videos with perfect lip sync and character consistency.
author: Vijay Thirugnanam
coverImage: ""
type: ex
createdTime: 2026-12-27T03:34:56.243Z
updatedTime: 2026-12-27T03:34:56.243Z
chatId: 5800a15a-63ad-4f53-8b25-378740b125f3
redirects: []
---
Creating a lifelike AI video from scratch involves several distinct stages: writing a script, choosing a voice in ElevenLabs, generating the voiceover audio, writing scene descriptions, maintaining a consistent character (such as a recurring persona like Claudia), and rendering the final video with accurate lip sync.

Rather than building separate integrations for **ChatGPT**, **Claude**, and **Grok**, the cleanest architecture is to build **one remote MCP (Model Context Protocol) server** backed by cloud object storage and an async job queue. Each AI host connects to the same `/mcp` endpoint and acts as the **director**—handling creative writing, iteration, and user decisions in chat while calling your MCP tools for every media step.

---

## Architecture Overview

There are three layers:

1. **The AI Host (ChatGPT, Claude, or Grok):** Handles the conversation, drafts scripts and scene prompts, asks the user to pick a voice or character, and invokes MCP tools in sequence.
2. **Your Remote MCP Server (HTTPS `/mcp`):** Exposes structured tools, manages per-project state, authenticates users (via OAuth 2.1 if multi-user), and talks to third-party media APIs (ElevenLabs, character storage, and lip-sync/video rendering providers).
3. **Storage + Async Worker Queue:** Stores generated assets (audio tracks, character reference images, rendered MP4s) in object storage (such as Cloudflare R2, S3, or Vercel Blob) and runs slow video rendering jobs in the background.

---

## Mapping the Video Pipeline to MCP Tools

A clean, modular tool surface keeps each step independent and easy to re-run:

1. **Script & Scene Descriptions** — `save_storyboard(project_id, script, scenes)`
   The LLM drafts and refines the script and scene descriptions directly in chat, then saves the approved version to the project record.
2. **Voice Selection (ElevenLabs)** — `list_voices()`
   Returns available ElevenLabs voices with their `voice_id`, descriptions, and preview audio URLs so the user can audition and select a voice.
3. **Audio Generation (ElevenLabs)** — `generate_audio(project_id, voice_id, script)`
   Calls the ElevenLabs text-to-speech API, uploads the resulting audio file to object storage, and returns the audio URL and duration.
4. **Consistent Character (e.g., Claudia)** — `set_character(project_id, character_id)`
   Attaches a locked character reference (portrait, character sheet, or model/LoRA reference stored on your server) so every scene preserves the same identity and look.
5. **Video Rendering + Lip Sync** — `start_render(project_id)`
   Combines the character reference, scene description, and ElevenLabs audio URL, submits the render to a lip-sync/video provider (such as Hedra, HeyGen, Sync.so, or a video generation model followed by a lip-sync pass), and immediately returns a `job_id`.
6. **Status & Final Output** — `get_render_status(job_id)`
   Returns the current job state (queued, rendering, failed, or complete) and, once finished, the final playable MP4 URL.

---

## Two Critical Design Rules

### 1. Make Video Rendering Asynchronous
Generating lifelike video with lip sync typically takes one to several minutes, while MCP tool calls in chat hosts time out after roughly 30–60 seconds. Never block an MCP tool call waiting for a render to finish. Instead, have `start_render` enqueue a background job (using a workflow runner like Inngest, Trigger.dev, or a job queue) and return a `job_id` immediately.

### 2. Keep Project State on Your Server, Not in Chat Context
Tie every artifact—script, `voice_id`, `audio_url`, `character_id`, scene prompts, and rendered clips—to a server-side `project_id`. If the user later says, *"Keep Claudia and the same voice, just re-record line 2 and re-render,"* the server can re-run only the changed steps without rebuilding the whole project from scratch.

---

## How the Experience Works Across Hosts

- **ChatGPT and Claude (MCP Apps UI):** Because both hosts implement the open **MCP Apps** standard, your MCP server can return lightweight HTML widgets rendered in a sandboxed iframe right inside the chat—such as playable ElevenLabs voice cards, character thumbnails, a live render progress bar, and an inline video player.
- **Grok / Grok Bot:** Connects to the exact same MCP server tools, orchestrating the full workflow and returning playable audio/video links or file attachments directly in conversation.

---

## Fast Prototyping Path

Before building a full multi-user MCP server with OAuth and custom UI widgets, you can validate the entire pipeline by scripting the core tool functions locally (ElevenLabs TTS + character reference + lip-sync API) and running them end to end. Once the output quality and lip sync meet your bar, wrapping those exact functions behind an HTTPS `/mcp` endpoint lets you plug the workflow straight into ChatGPT, Claude, and Grok.
