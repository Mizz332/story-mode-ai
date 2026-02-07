# 🎭 Story Mode AI – Project Context

## What is this project
Multiplayer AI-powered storytelling app for teens / Gen Z.
Friends create stories together in turns while AI acts as narrator / DM.

The app is focused on:
- fun, chaos, memes
- short sessions
- viral content export (TikTok / Reels)
- Polish / CEE audience

## Core features
- 3–8 players per room
- Invite by link or code
- Short turns (1–3 sentences per player)
- AI continues the story after each turn
- Realtime updates for all players
- AI generates:
  - story text
  - image per scene
  - short voice-over (5–10s)
- Story export as short video

## Target audience
- Teenagers (13–19)
- Mobile-first
- Likes roleplay, Discord, Roblox, TikTok storytelling
- Polish language with slang and local references

## Tech stack (fixed – do not change)
Frontend:
- React Native
- Expo
- TypeScript

Backend:
- Node.js
- Express
- Socket.io
- TypeScript

Infrastructure:
- Supabase (Postgres database, Auth, Realtime)
- Vercel (backend deployment)

AI:
- Claude API – story narration and continuation
- Image generation (Flux / Ideogram style)
- ElevenLabs – voice-over

## Core game loop
1. User logs in
2. Creates or joins a room
3. Players take turns writing actions
4. AI reacts immediately with narration
5. Story updates live for everyone
6. After several turns, story can be exported

## Modes
- normal – balanced storytelling
- chaos – random twists every turn
- safe – no NSFW, no extreme content

## Constraints
- MVP first, no overengineering
- Low cost per session
- App Store / Google Play compliant
- Polish language output by default
