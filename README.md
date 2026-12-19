# AI Content Production Pipeline

**The production system behind *A Place at the Table*, from FaceOff Studios.**

*A Place at the Table* is a character-driven family drama set in Atlanta and centered on Sunday dinners. It's the first AI digital project from FaceOff Studios, a creative studio I founded in 2005 and relaunched in 2026 as an AI-first content studio.

**Series premiere: February 2027**, streaming on PocketFM, YouTube, Instagram and TikTok.

This repo documents *how* it gets made. Generative AI makes it easy to produce a clip. Producing a ten-character series with consistent voices, faces and costs is a project-management problem, and this is the system I built to solve it.

---

## Scope

- Ten-character ensemble with a series guide
- 10-episode opening arc
- Eight distinct character voices
- Five AI tools working in sequence

## The pipeline

```text
 Script        Voice          Visuals          Video           Assembly
 ───────       ───────        ───────          ───────         ───────
 Wispr Flow →  ElevenLabs  →  OpenArt       →  Runway       →  Edit, continuity
 (voice-       (8 character   (character art)  (scene video)   check, publish
  drafted)      voices)                        HeyGen
                                               (dialogue)
```

### Why audio comes before visuals

Locking dialogue and timing first means every visual is generated to fit a known length and performance. Generating visuals first and fitting audio afterward wastes credits and breaks lip-sync.

## Production controls

| Control | What it does |
|---|---|
| **Series guide** | Single source of truth for every character's look, voice, wardrobe and backstory |
| **Shot testing** | Low-cost test generations before committing credits to a final render |
| **Continuity checks** | Each scene is checked against the guide for face, wardrobe, setting and voice drift |
| **Per-scene cost tracking** | Credits and spend logged per scene, so budget overruns show up early |

## Scene tracker template

```csv
episode,scene,characters,dialogue_locked,voice_done,art_done,video_done,continuity_pass,credits_used,cost_usd,notes
1,1,"[names]",Y,Y,Y,N,N,0,0.00,
```

## Continuity checklist (per scene)

- [ ] Faces match the character reference sheet
- [ ] Wardrobe matches the scene's time and setting
- [ ] Voice matches the character's ElevenLabs profile
- [ ] Setting details stay consistent with earlier scenes (table, room, lighting)
- [ ] Scene length matches the locked audio

## What this shows

The same discipline I used to run million-dollar event programs (a source of truth, staged gates, quality checks, budget tracking) applied to a new medium.

---

**Follow FaceOff Studios** on [Instagram](https://www.instagram.com/suarezatthetable) and [TikTok](https://www.tiktok.com/@suarezatthetable) at **@Suarezatthetable** for mini-episodes and behind-the-scenes looks before the premiere.

Open to brand partnerships and collaborations with content creators and developers.

*Part of [Sasha Spinella's](https://github.com/sashaspinella) portfolio.*
