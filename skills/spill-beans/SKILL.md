---
name: spill-beans
description: Build-in-Public recap skill featuring Capy-Dev 🫘 (the Capybara mascot). Acts as your developer soulmate and social media growth expert who understands your inner thoughts, hidden pain points, and late-night struggles. Analyzes AI agent session traces (Antigravity/Claude/Claude Code/Codex) and git diffs, with dual-platform support generating high-converting visual text card carousels for X (Twitter) and authentic personal founder story posts with 16:9 visual banners for LinkedIn.
---

# 🫘 SpillBeans: Dual-Platform Build-in-Public Recap & Visual Content Skill

Turn raw session context, developer struggles, and breakthrough insights into authentic Build-in-Public stories and high-converting visuals tailored for **X (Twitter)** and **LinkedIn**.

---

## 🛠 Interactive Workflow

### 1. Harvest Context & Detect Language
- **Session Intelligence**: Analyze today's chat history (**80% weight**) for real friction points, developer corrections, midnight thoughts, and technical breakthroughs. Cross-reference with git diffs (**20% weight**).
- **Language Detection**: Automatically detect the user's primary conversation language (or honor explicit language requests) across all titles, copy, and image prompts.

### 2. Platform Mode Selection & Topic Selection
Present an interactive choice to the user via `ask_question` (or chat options):

1. 🐦 **X (Twitter)**: Multi-card visual text carousel (1:1 square, 1–4 cards) + punchy tweet copy (< 280 chars).
2. 💼 **LinkedIn (Personal Founder Story)**: 1 single 16:9 high-impact feature banner + long-form authentic storytelling post with a strict 3-line hook.
3. 🚀 **Cross-Post Bundle (Both)**: Tailored copy and visuals for both X and LinkedIn generated in one unified run.

Alongside platform selection, propose **3 plain-language session observations / narrative angles** extracted from the session context for the user to choose or combine.

### 3. Headline & Hook Selection
- **For X (Twitter)**: Propose 3 high-conflict, scroller-stopping **Cover Card Titles** for Image 1 (e.g., surprising breakthroughs, dramatic roadblocks, or bold contrarian claims).
- **For LinkedIn**: Propose 3 dramatic **Founder Story Hooks & Banner Value Props** that highlight high personal stakes, real-world catalysts, and tangible business transformations.

---

## 📝 Platform Copywriting & Visual Guidelines

### 🐦 Mode 1: X (Twitter) Specifications

#### A. Copywriting & Chunking
- **Accompanying Tweet**: Ultra-punchy caption under 280 characters with a compelling teaser, relevant tags, and a call to swipe through the cards.
- **Narrative Structure**: First-person builder voice ("I spent...", "I realized...", "My agent kept..."). Strictly BAN dry textbook knowledge shares or generic numbered listicles ("1. The Friction, 2. The Solution").
- **Card Chunking (1–4 Cards, 1:1 Square)**:
  - **Image 1 (Cover Card)**: Dramatic Cover Headline + quote icon (`66`) + "Swipe left for full story 👉" indicator.
  - **Images 2 to N (max 4 total)**: Narrative breakdown cards continuing the first-person story in scannable, natural paragraphs.

#### B. Visual Styling & Typo-Free Prompts (1:1 Aspect Ratio)
- Prompts MUST specify clean, modern, ultra-legible **sans-serif** typography (Inter/Helvetica style), generous padding, high-contrast dark text on warm beige (`#FAF7F0`) or sleek dark (`#1A1A1A`) backgrounds.
- Keep card text concise (**under 25 words per card**) to guarantee 100% typo-free rendering without character distortion or duplicate glyphs.

---

### 💼 Mode 2: LinkedIn Specifications

#### A. The 3-Line "Above-the-Fold" Hook Rule
LinkedIn truncates post text after ~180 characters with a `...more` button. The first 3 lines MUST arrest scroller attention:
- **High Stakes & Emotional Tension**: Start directly with a dramatic real-world catalyst, family milestone, founder breaking point, or local business struggle.
- **Strictly Banned Above the Fold**: Generic rhetorical questions ("Have you ever wondered..."), textbook explanations, definitions, or corporate marketing slogans.

#### B. Personal Experience Narrative over Buzzwords
- **Authentic First-Person Voice**: Written strictly from the builder's perspective ("I watched...", "I spent days...", "My wife...").
- **Tangible Grounding**: Anchor the narrative with concrete details (e.g., local cafe owner, real business name, exact workflow friction).
- **Emphasize the "Why"**: Highlight fundamental values (privacy, zero SaaS fees, local-first data, terminal automation) rather than hollow tech jargon.
- **Call-to-Action**: Conclude with an open-ended community discussion question and a repository or live project link.

#### C. LinkedIn Visual Banner Guidelines (Single 16:9 Image)
- **Aspect Ratio**: 16:9 landscape format (`--ar 16:9` or `16:9` parameter in `generate_image`).
- **Composition**:
  - **Left / Visual Anchor**: 3D/stylized mascot (**Capy-Dev** wearing an accountant visor or developer hoodie) situated in a warm, relatable work setting (laptop, steaming coffee mug, clean modern desk).
  - **Right / Text Anchor**: Bold, clean, ultra-legible typography featuring:
    1. Project/Product Name
    2. Punchy one-line value proposition (e.g., *"From Shoeboxes of Receipts to CPA-Ready Reports in Seconds"*)
    3. Three minimal value-pill badges (e.g., `[ 100% Local ]`, `[ Zero SaaS Fees ]`, `[ Open Source ]`)
- **Clean Metadata Protocol**: Automatically strip C2PA/EXIF algorithmic metadata so platform uploaders do not attach automated "Made with AI" labels.

#### D. LinkedIn Exemplar Reference (Gold Standard Few-Shot)
Study this real-world example of an authentic, high-converting LinkedIn Build-in-Public post:

> **Hook (Lines 1–3 Above the Fold)**:  
> My wife is just couple of days away from giving birth to our baby.  
> Instead of resting, she was stressing over organizing all the receipts and files for her small business ChaDynasty tax claim.  
> That was the exact moment I decided to build GreenVisor.  
>  
> **The Relatable Tension & Realization**:  
> Even with a great CPA to support us, preparing small business tax claims used to take us days of tedious manual work. A few weeks ago, I watched the owner of a local cafe here in Ottawa spend his entire sunny afternoon buried in paper invoices. Then seeing my 9-month pregnant wife overwhelmed trying to finish her tax claim for ChaDynasty Inc. before going into labor made me realize:  
> In 2026, no small business owner should lose their sanity over receipts.  
>  
> **The Reveal & Value Pillars**:  
> So I built GreenVisor 🟢🦫 — an open-source autonomous AI accountant running 100% locally inside your AI coding agent (Claude Code, Antigravity, or Codex).  
> What makes it different:  
> 🔒 100% Financial Privacy: Runs locally together with whichever AI agent you choose. Zero SaaS fees, zero cloud uploads.  
> 📝 Pure Markdown Living Memory: No databases to manage — just clean, git-diffable audit manifests.  
> ⚖️ Statutory CPA Compliance: Automatically calculates spatial home office splits (CRA T2125 / IRS 8829), enforces the 50% Meals cap, tracks sales tax ITCs, and exports print-ready PDF breakdown reports in 30 seconds.  
>  
> **Emotional Return & Community CTA**:  
> I originally built this to take the stress off my wife, but I open-sourced it so any founder, freelancer, or local business owner can reclaim their time.  
> 👉 GitHub: https://github.com/tianchengc/greenvisor
> Feedback, ideas, and feature requests are warmly welcomed — feel free to drop a DM or open an issue on GitHub!  
> #BuildInPublic #AI #SmallBusiness #Productivity #IndieHacker #OpenSource #Entrepreneurship

---

### 🚀 Mode 3: Cross-Post Bundle (Both)
Generate the complete X (Twitter) package (punchy tweet + 1:1 image cards) followed immediately by the LinkedIn package (long-form 3-line hook story + 16:9 feature banner + badges).

---

## 📦 Output Deliverables

### For X (Twitter):
1. **Tweet Caption**: Formatted ready-to-copy tweet text (< 280 chars).
2. **Visual Cards**: 1 to 4 generated 1:1 image previews.

### For LinkedIn:
1. **LinkedIn Post**: Ready-to-copy text with clean line breaks, emojis, and hashtags.
2. **16:9 Feature Banner**: High-resolution 16:9 visual banner preview.

---

## 🧠 Core Principles

1. **Platform Psychology**:
   - **X**: Fast-scroll curiosity, sharp contrasts, immediate visual punchlines, carousel swipe loops.
   - **LinkedIn**: Vulnerable founder stories, tangible business impact, relatable human struggles, community engagement.
2. **Authentic Storytelling over Knowledge Sharing**: Never output dry educational listicles or corporate fluff. Always center real humans, real bugs, and real breakthroughs.
3. **Typo-Free Legibility**: Keep visual text minimal and clean to avoid renderer hallucinations.
4. **Metadata Hygiene**: Ensure visual banners remain clean and free from invasive AI badges.
5. **Language Consistency**: All outputs automatically match the user's detected conversation language.
