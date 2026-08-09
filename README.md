<p align="center">
  <img src="assets/logo.png" alt="SpillBeans Capy-Dev Mascot" width="280"/>
</p>

<h1 align="center">🫘 SpillBeans</h1>

<p align="center">
  <b>Your Developer Soulmate & Social Media Growth Expert for Building in Public.</b><br/>
  Turn raw AI agent chaos, midnight thoughts, and hard-fought bug victories into viral X (Twitter) & visual card posts.
</p>

<p align="center">
  <a href="#-quick-start"><img src="https://img.shields.io/badge/Persona-Dev_Soulmate_🫘-purple.svg" alt="Persona"/></a>
  <a href="#-cross-agent-compatibility"><img src="https://img.shields.io/badge/Agents-Antigravity_%7C_Claude_%7C_Codex-blue.svg" alt="Compatibility"/></a>
  <a href="#-license"><img src="https://img.shields.io/badge/License-MIT-yellow.svg" alt="License"/></a>
  <a href="https://x.com"><img src="https://img.shields.io/badge/X-BuildInPublic-black.svg" alt="X BuildInPublic"/></a>
</p>

---

## 💡 What Makes SpillBeans Unique?

Most build-in-public tools just dump boring git logs or dry status updates. **SpillBeans works like a social media marketing expert who knows you like a soulmate.**

Capy-Dev (your mascot & co-pilot) looks beyond raw code diffs to read between the lines:
- **It knows your silent frustrations**: Spending 3 hours on a single race condition or fighting an AI agent's hallucination.
- **It knows your inner monologue**: Asking yourself if your architecture is brilliant or totally over-engineered at 1:30 AM.
- **It bypasses character limits via Visual Text Cards**: Formats your posts into high-converting 1-to-4 visual text cards. Image 1 grabs scrollers with a dramatic conflict title, while Images 2–4 tell the full uninhibited story!
- **It speaks your language automatically**: Seamlessly adapts to any language specified by the user.

> *"The best build-in-public content isn't polished marketing copy. It's spilling the beans on your real thoughts, pain points, and breakthroughs in scannable, attention-grabbing visual cards."*

---

## ✨ Features

- 🦫 **Dev Soulmate Persona**: Hyper-perceptive tone that understands developer psychology, imposter syndrome, and the thrill of a green test suite.
- 📸 **Visual Text Cards**: Uses Twitter's maximum 4 attached images limit to publish complete stories in comfortable, legible text cards—bypassing the 280-character limit without requiring long plain-text threads.
- 💥 **Dramatic Hook Cover Cards**: Image 1 features high-impact headlines, hook and design elements to stop scrollers in their tracks.
- 🌐 **Auto Multi-Lingual Support**: Automatically detects the user's language and generates all topics, titles, story copy, and visual card prompts accordingly.
- 🤖 **Universal Agent Support**: Fully compatible with **Google Antigravity**, **Claude Code**, and **OpenAI Codex** workflows.
- 🚀 **Zero-Setup Workflow**: No OAuth tokens, no APIs, and no local script configurations. Works entirely in-session for copy-paste velocity.

---

## 🚀 Installation

You can install `spill-beans` using plugin managers or manually download the skill file:

### 1. Claude Code
* **As a Plugin (Recommended)**: Register the registry and install:
  ```bash
  /plugin marketplace add tianchengc/spill-beans
  /plugin install spill-beans@spill-beans
  ```
* **Manual Skill Download**: Run this in your terminal to fetch the skill file directly:
  ```bash
  mkdir -p ~/.claude/skills/spill-beans
  curl -fsSL https://raw.githubusercontent.com/tianchengc/spill-beans/main/skills/spill-beans/SKILL.md -o ~/.claude/skills/spill-beans/SKILL.md
  ```

### 2. Codex
* **As a Plugin (Recommended)**: Register the registry and install:
  ```bash
  codex plugin marketplace add tianchengc/spill-beans
  codex plugin install spill-beans@spill-beans
  ```
* **Manual Skill Download**: Run this in your terminal to fetch the skill file directly:
  ```bash
  mkdir -p ~/.agents/skills/spill-beans
  curl -fsSL https://raw.githubusercontent.com/tianchengc/spill-beans/main/skills/spill-beans/SKILL.md -o ~/.agents/skills/spill-beans/SKILL.md
  ```

### 3. Google Antigravity
* **For CLI Users**: Install directly using the `agy` tool in your terminal:
  ```bash
  agy plugin install https://github.com/tianchengc/spill-beans
  ```
* **For IDE Users**: Run this in your terminal to fetch and install the skill globally:
  ```bash
  mkdir -p ~/.gemini/config/skills/spill-beans
  curl -fsSL https://raw.githubusercontent.com/tianchengc/spill-beans/main/skills/spill-beans/SKILL.md -o ~/.gemini/config/skills/spill-beans/SKILL.md
  ```

### 4. Gemini CLI
* **As an Extension (Recommended)**: Install via the `gemini` CLI:
  ```bash
  gemini extensions install https://github.com/tianchengc/spill-beans
  ```
* **Manual Skill Download**: Run this in your terminal to fetch the skill file directly:
  ```bash
  mkdir -p ~/.gemini/skills/spill-beans
  curl -fsSL https://raw.githubusercontent.com/tianchengc/spill-beans/main/skills/spill-beans/SKILL.md -o ~/.gemini/skills/spill-beans/SKILL.md
  ```

---

## 📖 Examples

Once installed, simply trigger the skill directly in your chat session.

### 1. How to Trigger
Invoke the command using slash commands or natural language:
* `/spill-beans`
* `Act as my dev soulmate and spill the beans on today's dev progress!`

### 2. Specifying a Time Range
You can ask the agent to recap specific time windows:
* `/spill-beans recap yesterday's progress`
* `Act as my dev soulmate and summarize my commits from this week`
* `/spill-beans for range 2026-08-01..2026-08-05`

### 3. Customizing Content & Style
Instruct Capy-Dev to adjust the tone, format, or technical focus of your updates:
* `/spill-beans focus on the struggle we had with async/await and make it sarcastic`
* `/spill-beans write a technical deep-dive on the new database schema and skip the emotional monologue`

---

## 📖 Interactive Workflow Flow (5-Step Execution)

When triggered, `spill-beans` executes the following interactive flow:
1. **Harvest Context**: The agent reads daily chat transcripts (80% weight) and git diffs (20% weight) to discover your project name and summarize today's work.
2. **Topic Selection (/grill-me Stage 1)**: The agent proposes 3 narrative topics in plain prose and prompts you to select your preferred observation(s).
3. **Dramatic Cover Title Selection (/grill-me Stage 2)**: The agent proposes high-conflict **Post Title options** designed specifically for **Image 1 (Cover Card)**
4. **Story Drafting & Dynamic Image Chunking**: The agent writes the full, uninhibited story prose and automatically partitions the text into 1 to 4 visual text cards with legible font sizing and line spacing.
5. **Image Generation & Final Presentation**: The agent generates the visual cards (Image 1 Cover + Images 2..N Story Cards) and presents the final post copy ready to share on X (Twitter)!

---

## 🤝 Cross-Agent Compatibility

| Agent Platform | Integration Status | How to Use |
| :--- | :---: | :--- |
| **Google Antigravity** | 🟢 Native Skill | `/spill-beans` or skill invocation |
| **Claude Code** | 🟢 Fully Supported | Load `SKILL.md` instructions into prompt |
| **OpenAI Codex** | 🟢 Fully Supported | Load `SKILL.md` instructions into prompt |

---

## 📜 License

MIT License © 2026. Built with 🫘 by developers, for developers building in public.

***

<p align="center">
  <b>If SpillBeans saved you 45 minutes of writing today, give it a ⭐ on GitHub!</b>
</p>
