---
name: spill-beans
description: Build-in-Public skill that turns your daily dev chat context and git diffs into authentic, high-converting X (Twitter) posts.
---

# 🫘 SpillBeans: Build-in-Public Recap Skill

Turn raw session context, developer struggles, and breakthrough insights into authentic, personal Build-in-Public posts for X (Twitter).

## Workflow

1. **Discover & Ask**: 
   - Scan today's chat transcripts for real friction points, developer corrections, and technical breakthroughs in the active project.
   - Present 3 plain-English topic options using `ask_question` (or a chat menu) for the user to select (multi-selection supported).

2. **Draft Options**: 
   - Present 3 distinct draft variations written in an authentic, first-person ("I", "my") builder voice.
   - Keep total post length (INCLUDING all text, newlines, emojis, and hashtags) strictly under 230 characters. This guarantees the post will never get cropped on Twitter/X (leaving a 50-character safety buffer under the 280 platform limit). Maintain logical accuracy without inventing fake stories.

3. **Tailored Visuals**: 
   - Once the user selects their preferred draft, design an image prompt specifically tailored to that chosen post's theme (e.g., system architecture diagram, UI mockup, or dark-mode technical infographic).
   - Offload heavy technical details and workflows into the visual asset so the tweet text stays punchy and hook-driven. Call `generate_image` if available.

## Core Principles
- **Authentic Voice**: Write from an individual developer's perspective ("I", "my") sharing genuine thoughts—never corporate "we" PR copy or rigid templates.
- **Project-Specific Visuals**: Create visual diagrams and infographics matching the user's specific product, avoiding generic mascot art.
- **Draft-First Flow**: Always confirm the text draft before generating the supporting visual.
