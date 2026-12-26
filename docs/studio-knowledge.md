# Ultimate Film Studio AI – Complete Knowledge Document

## Overview
The Ultimate Film Studio is an AI-orchestrated production pipeline for generating brutal, historically accurate films and series in genres: History (especially WW2), Horror, Fantasy. Controlled via SuperGrok and multiple specialized bots. **Only original material or user-owned footage is processed. No downloading of third-party copyrighted films or series.**

## Core Components

### Open Source Tools
- **FFmpeg** (and ffmpeg.wasm): Multi-layer compositing, cutting, overlays, color grading, 100MB chunk export, client-side processing of own uploads
- **PySceneDetect**: Automatic scene and shot detection on own material
- **Whisper / whisper.cpp**: Transcription of own footage
- **auto-editor**: Cut silences
- **Kdenlive / Shotcut / OpenShot**: Full desktop NLE for perfect editing
- **Blender**: Advanced VFX and compositing
- **Piper**: Local TTS for original voice-overs
- **Remotion**: Programmatic video from code

### AI & Bots
- **Master Orchestrator Bot** (Ultimate BACUFFZ-Nebel Film Studio Orchestrator): Coordinates all bots
- **WW2 Film Crew Bot**: Historical accuracy, character lock, combat scenes
- **Nebel Genre-Archiv**: Atmosphere, fog, style packs for brutal genres
- **BACUFFZ Bots**: Style, grain, selective color
- **Antike Film Crew Bot**
- **TeraBox AI Pipeline Bot**: 100MB chunked export of own productions
- **Chef Studio Bot**: Overall management
- Integration with Grok (SuperGrok control), Perplexity, Claude, Deepseek, Gemini for research and prompting

### WW2 Studio (Massively Upgraded)
- Expanded crew: Director, DP, Military Advisor, Costume Specialist, Infantry Squad Leader, Rifleman, Tank Commander, Pilot, Officer, Medic
- Style: Gritty, dirty, exhausted, desaturated, documentary realism
- Character lock prompts for consistency on original generations
- 15-second combat scene templates

### Multi-Layer Video Building
- Background + characters + effects (blood, smoke, fog/Nebel, magic) overlays via FFmpeg
- Blend modes, masking, timing for brutal history or fantasy scenes

### Own Material Collection & Export
- User uploads own footage or AI-generated clips
- Library for own sequences (3-15s archive)
- Terabox / local storage for 100MB pieces of finished work
- Trailer specialist from own images and short clips

### Perfect Editing via SuperGrok
- Natural language German commands control the timeline and pipelines
- FFmpeg-based multi-track timeline in the website (own material)
- Desktop editors (Kdenlive recommended) for fine work
- Three agents (Bild, Schnitt, Ton) build films from sequences

## Workflow
1. Upload or generate own material / short sequences
2. Analyze with PySceneDetect / Whisper (local or CLI)
3. Use Master Orchestrator + specialized bots for script/prompts/crew via SuperGrok
4. Generate short clips (15s combat scenes) with character lock
5. Multi-layer composite on timeline
6. Edit perfectly (web + desktop OSS)
7. Export in chunks

## Website
Next.js 15 studio controlled entirely by SuperGrok natural language. Command dock interprets intents and drives the pipeline.

## Repository
https://github.com/castubenvoll-boop/film-studio-ai

All knowledge, crews, prompts, and plans are documented here and in the repo folders (crews/, scenes/, bots/, docs/, modules/).

Ready for further expansion with full frontend.
