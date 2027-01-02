**The best Claude Code skills and AI agent repos, picked by hand and refreshed every morning.**

![Updated daily](https://img.shields.io/badge/updated-daily%2010%3A00%20Cairo-ff6b6b?style=for-the-badge) ![Claude Code](https://img.shields.io/badge/Claude%20Code-skills-d97757?style=for-the-badge) ![PRs welcome](https://img.shields.io/badge/PRs-welcome-38d9a9?style=for-the-badge)

[🌐 Open the website](https://moaazroushdy.github.io/awesome-claude-code-skills-daily/) · [⭐ Star this repo](https://github.com/moaazroushdy/awesome-claude-code-skills-daily) · [💡 Suggest a repo](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/issues)

 

 

## ✨ Why this list

- 🧭 **One page instead of 40 tabs.** Every repo has a picture, a plain-words summary and a real use.
- 📥 **Three ways to install.** Download a ZIP, ask Claude to do it, or paste one line. No git needed.
- ⭐ **Real star counts**, so you see what the crowd already trusts.
- 🔄 **Fresh picks every day**, from GitHub trending and what builders share on YouTube and social.

## 🧠 What is a "skill"?

Think of a skill as a **recipe card for Claude**. It is a folder with instructions (and sometimes scripts) that teaches Claude one job, like auditing ads or writing a landing page. Drop the folder into \\\`~/.claude/skills/\\\` and Claude uses it when the task fits. Nothing more.

## 🚀 Pick your install style

| | Style | For whom | How |
|---|---|---|---|
| 🖱️ | **Download** | Never used git | Click the ZIP link in the entry, unzip, move the folder into \\\`~/.claude/skills/\\\` |
| 💬 | **Ask Claude** | Want zero typing | In Claude Code say: *"Install the skill from this GitHub link for me"* and paste the link |
| ⌨️ | **One line** | Like the terminal | Copy the one-liner from the entry |

> ⚠️ Skills can run code on your machine. Open the repo and read what it does first. The one-liners are best effort and not tested here, so check each repo's own README.

## ⚡ Quick picks

| 🎯 I want to... | Start with |
|---|---|
| 📣 Fix and scale paid ads | [claude-ads](#-claude-ads) |
| 🔍 Rank on Google | [claude-seo](#-claude-seo) |
| ✍️ Write copy that converts | [marketingskills](#-marketingskills) |
| 📍 Find local business leads | [google-maps-scraper](#-google-maps-scraper) |
| 🎬 Turn long videos into shorts | [autoclip](#-autoclip) |
| 📡 See what is trending now | [last30days-skill](#-last30days-skill) |

 

## 📌 Pinned

### 🧩 Impeccable

![Impeccable](assets/cards/new.svg)

**⭐ Stars:** ~135k · **🔗 Link:** [pbakaus/impeccable](https://github.com/pbakaus/impeccable) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A design vocabulary for coding agents: it installs a set of skills plus a detect command that scans a folder or a live URL and points at the slop. The README shows the same brief built with and without it.

**🎯 Use it to:** Audit a page you already shipped and get a list of what to fix.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/pbakaus/impeccable/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/pbakaus/impeccable for me\\\`
- ⌨️ One line: \\\`npx impeccable install\\\`

 

## 🔥 Today's new finds

 
**Last updated:** 2027-01-02

### 🧩 Unslop Dashboard

![Unslop Dashboard](assets/cards/new.svg)

**⭐ Stars:** ~1.5k · **🔗 Link:** [yasirnoori/unslop-dashboard](https://github.com/yasirnoori/unslop-dashboard) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-31
**📄 Licence:** MIT

**🧩 What it is:** A skill that takes an AI-made dashboard and reworks it one layer at a time: spacing to a single scale, colour down to one accent, one icon set, big numbers with quiet labels, then small charts drawn from your real data. It lists your content first and checks it at the end so names, numbers and dates survive the redesign, and it ships the CSS and chart code it works from.

**🎯 Use it to:** Turn a working but generic admin panel into something that looks designed without rebuilding the data layer.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/yasirnoori/unslop-dashboard/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/yasirnoori/unslop-dashboard and then unslop my dashboard`
- ⌨️ One line: `git clone https://github.com/yasirnoori/unslop-dashboard.git && mkdir -p ~/.claude/skills && cp -r unslop-dashboard/unslop-dashboard ~/.claude/skills/`

### 🧩 Social Media Skills

![Social Media Skills](assets/cards/new.svg)

**⭐ Stars:** ~735 · **🔗 Link:** [blacktwist/social-media-skills](https://github.com/blacktwist/social-media-skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-24
**📄 Licence:** MIT

**🧩 What it is:** A catalogue of skills for social content across text-first and visual-first platforms, installed a skill at a time: post writers, hook writers, and the analysis pieces around them. It installs into the shared agents folder and symlinks into Claude Code, so the same skill works in whichever agent you open.

**🎯 Use it to:** Take only the post and hook writing pieces when you want a specific format, not another whole content system.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/blacktwist/social-media-skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the post-writer and hook-writer skills from https://github.com/blacktwist/social-media-skills`
- ⌨️ One line: `npx skills add blacktwist/social-media-skills`

### 🧩 ECC

![ECC](assets/cards/new.svg)

**⭐ Stars:** ~333k · **🔗 Link:** [affaan-m/ECC](https://github.com/affaan-m/ECC) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2027-01-02
**📄 Licence:** MIT

**🧩 What it is:** An engineering system for a coding agent rather than a single skill: it plans before building, tests, reviews its own work from a fresh context, remembers what mattered and turns repeated wins into reusable skills. Installs as one plugin across Claude Code, Codex and other harnesses, with profiles so you can start minimal and add capability groups.

**🎯 Use it to:** Give the agent a fixed loop, plan then test then review, instead of rebuilding that process in every prompt.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/affaan-m/ECC/archive/HEAD.zip)
- 💬 Ask Claude: `Add the ECC marketplace from https://github.com/affaan-m/ECC and install the ecc plugin with the minimal profile`
- ⌨️ One line: `/plugin marketplace add https://github.com/affaan-m/ECC` then `/plugin install ecc@ecc`
## 📣 Ads

### 📣 claude-ads

![claude-ads](assets/cards/claude-ads.svg)

**⭐ Stars:** ~12.2k · **🔗 Link:** [AgriciDaniel/claude-ads](https://github.com/AgriciDaniel/claude-ads) · **🏷️ Category:** Ads
**🕒 Last push:** 2026-12-13

**🧩 What it is:** An ad-audit skill covering 12 platforms, including Google, Meta, YouTube, LinkedIn and TikTok. It checks an account against evidence and produces structured reports.

**🎯 Use it to:** Find wasted spend and weak creative before you raise your budget.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/AgriciDaniel/claude-ads/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/AgriciDaniel/claude-ads for me\\\`
- ⌨️ One line: \\\`npx degit AgriciDaniel/claude-ads ~/.claude/skills/claude-ads\\\`

## 📈 Marketing & Business

### 📈 marketingskills

![marketingskills](assets/cards/marketingskills.svg)

**⭐ Stars:** ~70.7k · **🔗 Link:** [coreyhaines31/marketingskills](https://github.com/coreyhaines31/marketingskills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A big pack of marketing skills: conversion work, copywriting, SEO, analytics and growth engineering.

**🎯 Use it to:** Draft landing pages, offers, emails and launch plans in one session.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/coreyhaines31/marketingskills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/coreyhaines31/marketingskills for me\\\`
- ⌨️ One line: \\\`npx degit coreyhaines31/marketingskills/skills ~/.claude/skills\\\`

### 📈 ColdIQ GTM Skills

![ColdIQ GTM Skills](assets/cards/coldiq-gtm-skills.svg)

**⭐ Stars:** ~348 · **🔗 Link:** [sachacoldiq/ColdIQ-s-GTM-Skills](https://github.com/sachacoldiq/ColdIQ-s-GTM-Skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-11-04

**🧩 What it is:** B2B selling kit: sales trigger lists, email templates, go-to-market plays and enrichment workflows.

**🎯 Use it to:** Build a cold outreach sequence aimed at companies.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/sachacoldiq/ColdIQ-s-GTM-Skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/sachacoldiq/ColdIQ-s-GTM-Skills for me\\\`
- ⌨️ One line: \\\`npx degit sachacoldiq/ColdIQ-s-GTM-Skills ~/.claude/skills/coldiq\\\`

### 📈 claude-seo

![claude-seo](assets/cards/claude-seo.svg)

**⭐ Stars:** ~37.5k · **🔗 Link:** [AgriciDaniel/claude-seo](https://github.com/AgriciDaniel/claude-seo) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-16

**🧩 What it is:** An SEO skill with many sub-skills for technical checks, schema, local and international SEO, and reports.

**🎯 Use it to:** Audit your live site and get a ranked fix list.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/AgriciDaniel/claude-seo/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/AgriciDaniel/claude-seo for me\\\`
- ⌨️ One line: \\\`npx degit AgriciDaniel/claude-seo ~/.claude/skills/claude-seo\\\`

### 📈 knowledge-work-plugins

![knowledge-work-plugins](assets/cards/knowledge-work-plugins.svg)

**⭐ Stars:** ~38.9k · **🔗 Link:** [anthropics/knowledge-work-plugins](https://github.com/anthropics/knowledge-work-plugins) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-18

**🧩 What it is:** Anthropic's own plugins for office and knowledge work.

**🎯 Use it to:** Plan campaigns and write reports without leaving Claude.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/anthropics/knowledge-work-plugins/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/anthropics/knowledge-work-plugins for me\\\`
- ⌨️ One line: \\\`npx degit anthropics/knowledge-work-plugins ~/claude-plugins\\\`

### 📈 Copywriting

![Copywriting](assets/cards/new.svg)

**⭐ Stars:** ~68.7k · **🔗 Link:** [coreyhaines31/marketingskills/skills/copywriting](https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A skill for writing or rewriting page copy (homepage, landing, pricing) and choosing which headline and promise to lead with. Stars are for the whole marketingskills repo.

**🎯 Use it to:** Write a landing page that says one clear thing and asks for the click.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/coreyhaines31/marketingskills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/coreyhaines31/marketingskills/tree/main/skills/copywriting for me\\\`
- ⌨️ One line: \\\`npx degit coreyhaines31/marketingskills/skills/copywriting ~/.claude/skills/copywriting\\\`

### 📈 Conversion Rate Optimization (CRO)

![Conversion Rate Optimization (CRO)](assets/cards/new.svg)

**⭐ Stars:** ~68.7k · **🔗 Link:** [coreyhaines31/marketingskills/skills/cro](https://github.com/coreyhaines31/marketingskills/tree/main/skills/cro) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A skill that reviews a page or form and tells you what to change first to get more sign-ups or sales. Stars are for the whole marketingskills repo.

**🎯 Use it to:** Find out why a page is not converting.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/coreyhaines31/marketingskills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/coreyhaines31/marketingskills/tree/main/skills/cro for me\\\`
- ⌨️ One line: \\\`npx degit coreyhaines31/marketingskills/skills/cro ~/.claude/skills/cro\\\`

### 📈 Claude Code Skills & Plugins (alirezarezvani)

![Claude Code Skills & Plugins (alirezarezvani)](assets/cards/new.svg)

**⭐ Stars:** ~31.9k · **🔗 Link:** [alirezarezvani/claude-skills](https://github.com/alirezarezvani/claude-skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-05

**🧩 What it is:** Hundreds of skills across engineering, product, marketing and finance, with an install route for Claude Code and a dozen other agents.

**🎯 Use it to:** Pick business-side skills (marketing, product, finance) from one place.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/alirezarezvani/claude-skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/alirezarezvani/claude-skills for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/alirezarezvani/claude-skills\\\`

### 📈 Distilly

![Distilly](assets/cards/new.svg)

**⭐ Stars:** ~27.6k · **🔗 Link:** [titanwings/distilly](https://github.com/titanwings/distilly) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-10-13

**🧩 What it is:** Turns a person’s messages, documents or interviews into a reusable profile, so an agent can write and decide the way that person does.

**🎯 Use it to:** Give Claude a client’s or a founder’s voice before writing for them.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/titanwings/distilly/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/titanwings/distilly for me\\\`
- ⌨️ One line: \\\`npx degit titanwings/distilly ~/.claude/skills/distilly\\\`

### 📈 Humanizer

![Humanizer](assets/cards/new.svg)

**⭐ Stars:** ~86.6k · **🔗 Link:** [blader/humanizer](https://github.com/blader/humanizer) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-19

**🧩 What it is:** A skill built on Wikipedia's guide to spotting AI writing. It rewrites the tells, like the "not just X but Y" line and the staged run-up, so text reads like a person wrote it without changing what it says.

**🎯 Use it to:** Make a LinkedIn post or a cold email stop sounding machine-written.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/blader/humanizer/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/blader/humanizer for me\\\`
- ⌨️ One line: \\\`npx skills add blader/humanizer\\\`

### 📈 REM (Reverse Engineer Marketing)

![REM (Reverse Engineer Marketing)](assets/cards/new.svg)

**⭐ Stars:** ~1.8k · **🔗 Link:** [dansugc/reverse-engineer-marketing](https://github.com/dansugc/reverse-engineer-marketing) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-14
**📄 Licence:** MIT

**🧩 What it is:** Paste a competitor's link and it collects the public evidence of how that company gets customers - which ads have run for months, tracking pixels, SEO page templates, organic social, the funnel - then writes the playbook, citing the source for every claim and listing what it could not see. Runs as a CLI, an MCP server or a local web app on your own Claude Code or Codex plan.

**🎯 Use it to:** See what is already working for a competitor before writing a single ad.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/dansugc/reverse-engineer-marketing/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the tool from https://github.com/dansugc/reverse-engineer-marketing for me\\\`
- ⌨️ One line: \\\`npx reverse-engineer-marketing \\\`

### 📈 Stickman Video Director

![Stickman Video Director](assets/cards/new.svg)

**⭐ Stars:** ~16.2k · **🔗 Link:** [kaomei/stickman-video-director](https://github.com/kaomei/stickman-video-director) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-21
**📄 Licence:** MIT

**🧩 What it is:** One message to your agent and a finished stickman video comes back: it writes the script, boards the shots, and either renders them with a video model or animates them in code so no video credits are spent. The README carries sample videos for every visual style plus a finishing kit of thumbnail, five titles and description.

**🎯 Use it to:** Make faceless explainers without a camera, a face or an editor.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/kaomei/stickman-video-director/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Help me install this skill: https://github.com/kaomei/stickman-video-director\\\`
- ⌨️ One line: \\\`npx skills add kaomei/stickman-video-director --skill directing-stickman-videos\\\`

### 📈 OpenShorts

![OpenShorts](assets/cards/new.svg)

**⭐ Stars:** ~11.1k · **🔗 Link:** [mutonby/openshorts](https://github.com/mutonby/openshorts) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-20
**📄 Licence:** MIT

**🧩 What it is:** The open-source OpusClip alternative: a long video goes in, ranked 9:16 clips come out with captions and reframed framing. It runs on your own machine or on its hosted cloud, and the README puts its own comparison table against OpusClip, Vizard and Klap.

**🎯 Use it to:** Turn one long recording into a week of Shorts without a subscription.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/mutonby/openshorts/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the tool from https://github.com/mutonby/openshorts for me\\\`
- ⌨️ One line: \\\`pip install openshorts\\\` (or \\\`uvx openshorts\\\`)

### 📈 Instagram Agent Skill

![Instagram Agent Skill](assets/cards/new.svg)

**⭐ Stars:** ~15.1k · **🔗 Link:** [Jakeschincariol/instagram-agent-skill](https://github.com/Jakeschincariol/instagram-agent-skill) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-09-13
**📄 Licence:** MIT

**🧩 What it is:** Thirteen Claude skills that run an Instagram account between them: one writes Reels off 26 hook formulas and scores the hook before you shoot, the others cover captions, carousels, the posting rhythm and the reply. No signup, no API key, nothing to connect.

**🎯 Use it to:** Turn posting into a scored, repeatable process instead of a daily scramble.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Jakeschincariol/instagram-agent-skill/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skills from https://github.com/Jakeschincariol/instagram-agent-skill for me\\\`
- ⌨️ One line: \\\`/plugin marketplace add Jakeschincariol/instagram-agent-skill\\\` then \\\`/plugin install instagram-agent\\\`

### 📈 MoneyPrinterTurbo

![MoneyPrinterTurbo](assets/cards/new.svg)

**⭐ Stars:** ~152k · **🔗 Link:** [harry0703/MoneyPrinterTurbo](https://github.com/harry0703/MoneyPrinterTurbo) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-21
**📄 Licence:** MIT

**🧩 What it is:** Give it a topic or a keyword and it writes the script, picks matching footage, generates the subtitles and background music, and renders a finished HD short. Runs on your own machine through Python or Docker, with a web panel for batches of videos.

**🎯 Use it to:** Produce a run of shorts from a list of topics without editing each one.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/harry0703/MoneyPrinterTurbo/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the tool from https://github.com/harry0703/MoneyPrinterTurbo for me\\\`
- ⌨️ One line: \\\`python -m pip install mpt\\\`

### 📈 LinkedIn Skills

![LinkedIn Skills](assets/cards/new.svg)

**⭐ Stars:** ~10k · **🔗 Link:** [sergebulaev/linkedin-skills](https://github.com/sergebulaev/linkedin-skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-15
**📄 Licence:** MIT

**🧩 What it is:** Twelve Claude skills that write LinkedIn posts, comments and replies in your voice: they draft, strip the AI tells, and stop and wait for your approval before anything is published. No coding, and the README is written for people who have never opened a terminal.

**🎯 Use it to:** Keep posting on LinkedIn without sounding like a bot wrote it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/sergebulaev/linkedin-skills/archive/HEAD.zip)
- 💬 Ask Claude: \`Install the skills from https://github.com/sergebulaev/linkedin-skills for me\`
- ⌨️ One line: \`/plugin marketplace add sergebulaev/linkedin-skills\`

### 📈 YouTube Agent Skill

![YouTube Agent Skill](assets/cards/new.svg)

**⭐ Stars:** ~13k · **🔗 Link:** [Jakeschincariol/youtube-agent-skill](https://github.com/Jakeschincariol/youtube-agent-skill) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-09-16
**📄 Licence:** MIT

**🧩 What it is:** Eleven Claude skills that run a YouTube channel: one writes the script off 21 hook formulas and scores the hook before a take is wasted, another judges the title and the thumbnail as one pairing, and the rest cover the rest of the upload. Free, MIT, no API key.

**🎯 Use it to:** Score the hook and the packaging before the film is made, not after.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Jakeschincariol/youtube-agent-skill/archive/HEAD.zip)
- 💬 Ask Claude: \`Install the skills from https://github.com/Jakeschincariol/youtube-agent-skill for me\`
- ⌨️ One line: \`/plugin marketplace add Jakeschincariol/youtube-agent-skill\` then \`/plugin install youtube-agent\`

### 📈 YouTube Automation Agent

![YouTube Automation Agent](assets/cards/new.svg)

**⭐ Stars:** ~6k · **🔗 Link:** [darkzOGx/youtube-automation-agent](https://github.com/darkzOGx/youtube-automation-agent) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-11
**📄 Licence:** MIT

**🧩 What it is:** An agent that runs a YouTube channel end to end with you approving every video before it goes out: it spots outlier topics, ingests a URL or a repo, writes the script, generates narration and visuals, and masters a real MP4 to -14 LUFS broadcast loudness with kinetic captions. Docker or npm, and nothing publishes without your yes.

**🎯 Use it to:** Run a faceless channel as a pipeline that still has a human gate on it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/darkzOGx/youtube-automation-agent/archive/HEAD.zip)
- 💬 Ask Claude: `Install the agent from https://github.com/darkzOGx/youtube-automation-agent for me`
- ⌨️ One line: `npx youtube-automation-agent create "Why the Concorde failed" --short`

### 📈 Cinetic

![Cinetic](assets/cards/new.svg)

**⭐ Stars:** ~17.5k · **🔗 Link:** [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-19
**📄 Licence:** MIT

**🧩 What it is:** A motion design skill for coding agents: give it a brief for a launch, a feature demo or an explainer and Cinetic Studio writes the script, animates the artwork, cuts to the music and checks the export before handing it over - and you get the film plus the code to change it. The README opens with a 60-second showcase it made itself.

**🎯 Use it to:** Ship a launch film from code, with an edit you can actually open.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Leonxlnx/cinetic/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/Leonxlnx/cinetic for me`
- ⌨️ One line: `npx skills add Leonxlnx/cinetic --skill cinetic-studio`

### 📈 Claude Remotion Skill

![Claude Remotion Skill](assets/cards/new.svg)

**⭐ Stars:** ~2.1k · **🔗 Link:** [haidrrrry/claude-remotion-skill](https://github.com/haidrrrry/claude-remotion-skill) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-08
**📄 Licence:** MIT

**🧩 What it is:** A skill that teaches the agent to build motion graphics and edited video with Remotion, so the film is React code that renders to MP4 rather than a timeline someone has to reopen. Clone, npm install, and the agent writes the compositions.

**🎯 Use it to:** Make a video that can be re-rendered with new numbers instead of re-edited.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/haidrrrry/claude-remotion-skill/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/haidrrrry/claude-remotion-skill for me`
- ⌨️ One line: `git clone https://github.com/haidrrrry/claude-remotion-skill.git` then `npm install`

### 📈 Social Media Research Skills

![Social Media Research Skills](assets/cards/new.svg)

**⭐ Stars:** ~10k · **🔗 Link:** [ScrapeCreators/social-media-research-skills](https://github.com/ScrapeCreators/social-media-research-skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-11
**📄 Licence:** see repo

**🧩 What it is:** Agent skills for reading social platforms properly: finding outlier posts, mining comments, summarising transcripts and tearing down a competitor's content, with the research steps written down instead of improvised per prompt.

**🎯 Use it to:** Find what actually outperformed in a niche before planning a post.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/ScrapeCreators/social-media-research-skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/ScrapeCreators/social-media-research-skills for me`
- ⌨️ One line: `npx skills add ScrapeCreators/social-media-research-skills`

### 📈 Shorts Studio Skills

![Shorts Studio Skills](assets/cards/new.svg)

**⭐ Stars:** ~1k · **🔗 Link:** [fahniazz/shorts-studio-skills](https://github.com/fahniazz/shorts-studio-skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-22
**📄 Licence:** MIT

**🧩 What it is:** Skills for making vertical shorts with an agent, built around Remotion and Three.js so the video is code that renders rather than a timeline to reopen. The repo ships a CI check and lists the toolchain (git, node, python, ffmpeg) before it asks you to install anything.

**🎯 Use it to:** Render shorts from a script with a repeatable pipeline.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/fahniazz/shorts-studio-skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/fahniazz/shorts-studio-skills for me`
- ⌨️ One line: `git clone https://github.com/fahniazz/shorts-studio-skills.git`

### 📈 ContentSkills

![ContentSkills](assets/cards/new.svg)

**⭐ Stars:** ~1k · **🔗 Link:** [blotato/contentskills](https://github.com/blotato/contentskills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-22
**📄 Licence:** see repo

**🧩 What it is:** A plugin for short vertical video with a review step built in: the agent writes a storyboard and sends a link, you watch the live preview, leave notes and approve, and the video gets made. The same plugin carries the writing skills for brand and copy.

**🎯 Use it to:** Keep your hands on the approval without doing the assembly.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/blotato/contentskills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the plugin from https://github.com/blotato/contentskills for me`
- ⌨️ One line: `/plugin marketplace add blotato/contentskills` then `/plugin install contentskills --marketplace blotato/contentskills`

### 🧩 Agent Reach

![Agent Reach](assets/cards/new.svg)

**⭐ Stars:** ~129k · **🔗 Link:** [Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-28
**📄 Licence:** MIT

**🧩 What it is:** A skill that gives the agent a way into the places short-form content actually lives: Xiaohongshu, Bilibili, YouTube and Reddit, reading the posts and the comments under them in place instead of just searching titles. It installs by handing the agent its own install doc, and the README warns that the same-named package on PyPI is not this project.

**🎯 Use it to:** Read what people really say under a post or a video when you need a grounded read on a topic, a niche or a competitor.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Panniantong/Agent-Reach/archive/HEAD.zip)
- 💬 Ask Claude: `Install Agent Reach from https://raw.githubusercontent.com/Panniantong/Agent-Reach/main/docs/install.md`

### 🧩 HireReady

![HireReady](assets/cards/new.svg)

**⭐ Stars:** ~389 · **🔗 Link:** [Charliecl-Lau/HireReady](https://github.com/Charliecl-Lau/HireReady) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-24
**📄 Licence:** MIT

**🧩 What it is:** Three skills for a job search that each stand alone: benchmark a resume against a posting, rewrite it for that posting, and run the application. Installed one at a time, so you take the piece you need.

**🎯 Use it to:** Find out where your resume actually stands against a job description before you send it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Charliecl-Lau/HireReady/archive/HEAD.zip)
- 💬 Ask Claude: `Install the resume benchmark skill from https://github.com/Charliecl-Lau/HireReady for me`
- ⌨️ One line: `npx skills add Charliecl-Lau/HireReady --skill benchmark-resume --agent claude-code --global`

### 🧩 Power BI Agentic Development

![Power BI Agentic Development](assets/cards/new.svg)

**⭐ Stars:** ~1.1k · **🔗 Link:** [data-goblin/power-bi-agentic-development](https://github.com/data-goblin/power-bi-agentic-development) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-22
**📄 Licence:** GPL-3.0

**🧩 What it is:** A plugin marketplace that teaches an agent Power BI and Microsoft Fabric: the data model, DAX, and building the report itself. Installed as a marketplace, so you pull only the plugins you need, and it ships on a weekly cadence.

**🎯 Use it to:** Hand a reporting job to the agent inside Power BI instead of writing the measures and visuals yourself.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/data-goblin/power-bi-agentic-development/archive/HEAD.zip)
- 💬 Ask Claude: `Add the marketplace from https://github.com/data-goblin/power-bi-agentic-development and install its Power BI skills`
- ⌨️ One line: `claude plugin marketplace add data-goblin/power-bi-agentic-development`

### 🧩 AutoInternship

![AutoInternship](assets/cards/new.svg)

**⭐ Stars:** ~470 · **🔗 Link:** [pqthangv/AutoInternshipClaude](https://github.com/pqthangv/AutoInternshipClaude) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-29
**📄 Licence:** MIT

**🧩 What it is:** Two skills plus a Chrome extension for applying to internships: it takes the postings from a text file, tailors a one-page resume for each, fills the forms and stops before Submit so you check each one, then keeps a tracker. Resume comes in as LaTeX or Word, and the README is explicit that nothing is submitted without you.

**🎯 Use it to:** Turn a folder with your resume and a list of job links into filled applications you only have to review and send.

**📥 Install**
- 🖱️ Download: [skills ZIP](https://github.com/pqthangv/AutoInternshipClaude/releases/latest/download/internship-application.zip) (plus the tracker ZIP on the releases page)
- 💬 Ask Claude: `Upload the two skills ZIPs from https://github.com/pqthangv/AutoInternshipClaude/releases and set up my job-search folder`

### 🧩 Ghost Editor

![Ghost Editor](assets/cards/new.svg)

**⭐ Stars:** ~1.8k · **🔗 Link:** [kurbaitaev/ghost-editor](https://github.com/kurbaitaev/ghost-editor) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-29
**📄 Licence:** MIT

**🧩 What it is:** A video skill for turning one raw talking-head phone recording into a finished vertical reel: it picks the takes, cuts the stumbles, applies effects from the 21 styles in the repo and renders 1080x1920 on your Mac. The README shows a batch of 21 reels in under four hours. Publishing to Instagram, TikTok or Shorts is an optional partner add-on; the editing works without it.

**🎯 Use it to:** Get from an unedited recording to a publishable reel without sitting in an editor.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/kurbaitaev/ghost-editor/archive/HEAD.zip)
- 💬 Ask Claude: `Add the marketplace from https://github.com/kurbaitaev/ghost-editor and install ghost-editor`
- ⌨️ One line: `/plugin marketplace add kurbaitaev/ghost-editor` then `/plugin install ghost-editor@ghost-editor`

### 🧩 Job Agent

![Job Agent](assets/cards/new.svg)

**⭐ Stars:** ~211 · **🔗 Link:** [kevin-2023-code/job-agent](https://github.com/kevin-2023-code/job-agent) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-24
**📄 Licence:** MIT

**🧩 What it is:** Job-search skills that install into whichever agent you already use: it finds roles, checks each posting is still open, scores them against your goals, tailors the resume without adding anything, then applies the way you set it, either submitting or stopping at the Submit button. It keeps a tracker and can run the whole loop daily on your own machine.

**🎯 Use it to:** Put the searching and form-filling part of a job hunt on a schedule while you keep the decision.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/kevin-2023-code/job-agent/archive/HEAD.zip)
- 💬 Ask Claude: `Install the job-agent skills from https://github.com/kevin-2023-code/job-agent for me`
- ⌨️ One line: `npx -y github:kevin-2023-code/job-agent install`

### 🧩 varg Video Skills

![varg Video Skills](assets/cards/new.svg)

**⭐ Stars:** ~156 · **🔗 Link:** [vargHQ/skills](https://github.com/vargHQ/skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-30
**📄 Licence:** MIT

**🧩 What it is:** A set of 91 open-source skills that take one request, like a UGC ad for a product, and return a finished MP4: UGC ads, product videos, music videos, consistent characters, talking avatars, captions and motion graphics. Installed as a whole marketplace or one skill at a time, so you can take just the caption or character piece.

**🎯 Use it to:** Get a finished vertical video out of a single sentence when you need something in a specific ad or explainer shape.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/vargHQ/skills/archive/HEAD.zip)
- 💬 Ask Claude: `Add the marketplace from https://github.com/vargHQ/skills and install the video skills I pick`
- ⌨️ One line: `npx skills add vargHQ/skills`

### 🧩 Paper Reel

![Paper Reel](assets/cards/new.svg)

**⭐ Stars:** ~180 · **🔗 Link:** [haiderfarooq3/paper-reel](https://github.com/haiderfarooq3/paper-reel) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-27
**📄 Licence:** MIT

**🧩 What it is:** A skill that makes faceless 9:16 explainer reels in a cut-paper style: flat textured shapes, a box mascot in a different hat each scene, a headline sign, rubber stamps, counters and captions that pop in one after another. It renders through Playwright, so the style is code you can change rather than a template you fight.

**🎯 Use it to:** Give an explainer or a listicle a look that is not the usual stock-footage Short.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/haiderfarooq3/paper-reel/archive/HEAD.zip)
- 💬 Ask Claude: `Install the paper-reel skill from https://github.com/haiderfarooq3/paper-reel into ~/.claude/skills and set up its dependencies`
- ⌨️ One line: `git clone https://github.com/haiderfarooq3/paper-reel "$HOME/.claude/skills/paper-reel" && cd "$HOME/.claude/skills/paper-reel" && npm install && npx playwright install chromium`

### 🧩 Career Ops

![Career Ops](assets/cards/new.svg)

**⭐ Stars:** ~92.3k · **🔗 Link:** [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2027-01-01
**📄 Licence:** MIT

**🧩 What it is:** A job search agent that runs on your own machine: it reads your CV, walks you through your profile by chatting on first launch, pulls roles from portals and LinkedIn alert emails into a dashboard, scores them, keeps a tracker with follow-up reminders, and adds an offer-reading companion and a salary-gap view. Optional plugins for Gmail, Notion and Apify, all off by default.

**🎯 Use it to:** Keep the searching, tracking and follow-ups of a job hunt in one place instead of a spreadsheet.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/career-ops-hq/career-ops/archive/HEAD.zip)
- 💬 Ask Claude: `Set up career-ops from https://github.com/career-ops-hq/career-ops in a new folder and walk me through my profile`
- ⌨️ One line: `npx @santifer/career-ops init`

### 🧩 OpenMotion

![OpenMotion](assets/cards/new.svg)

**⭐ Stars:** ~22k · **🔗 Link:** [nexu-io/openmotion](https://github.com/nexu-io/openmotion) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2027-01-01
**📄 Licence:** Apache-2.0

**🧩 What it is:** An open-source motion and video tool built around Claude: skills that turn a request into a rendered motion piece, positioned as the free answer to CapCut's motion templates. It installs skill by skill, so you can take the director, the template-to-video path or the recreate-a-reference path on its own, and it needs no Node or FFmpeg setup on your side.

**🎯 Use it to:** Get motion graphics or a templated video out of a sentence without opening a timeline editor.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/nexu-io/openmotion/archive/HEAD.zip)
- 💬 Ask Claude: `Install the openmotion skill from https://github.com/nexu-io/openmotion for me`
- ⌨️ One line: `npx skills add nexu-io/openmotion --skill openmotion`

### 🧩 AutoClip

![AutoClip](assets/cards/new.svg)

**⭐ Stars:** ~25.9k · **🔗 Link:** [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-31
**📄 Licence:** MIT

**🧩 What it is:** Local-first clipping for podcasts, interviews and streams: hand it a long video, a link or a live stream and it returns ready-to-post clips with smart reframing, captions, covers and titles. Everything runs on your machine with FFmpeg, and it also ships an MCP server so an agent can drive it.

**🎯 Use it to:** Turn one long recording into a batch of vertical clips without uploading it to a cloud clipper.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/zhouxiaoka/autoclip/archive/HEAD.zip)
- 💬 Ask Claude: `Install the autoclip skill from https://github.com/zhouxiaoka/autoclip and check FFmpeg is set up`
- ⌨️ One line: `npx skills add zhouxiaoka/autoclip`

## 👤 Owner updates

 
What he added to this repo himself. Not third-party finds, and not counted with them.

### 👤 Hooks Mandatory

![Hooks Mandatory](assets/cards/new.svg)

**⭐ Stars:** his repo · **🔗 Link:** [skills/hook-taxonomy-mandatory](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/tree/main/skills/hook-taxonomy-mandatory) · **🏷️ Category:** Owner updates
**🕒 Last push:** 2026-12-20

**🧩 What it is:** A 36-type hook taxonomy with a gate every script and render has to pass: declared hook types, the source scene, frame 0, the first line and sound, the open question, the stakes and the payoff times. Its story law is to open at the most exciting scene, withhold the outcome, then return for the payoff.

**🎯 Use it to:** Stop a film starting with a greeting, a logo or a definition.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/archive/HEAD.zip)
- 💬 Ask Claude: `Read https://github.com/moaazroushdy/awesome-claude-code-skills-daily/blob/main/skills/hook-taxonomy-mandatory/SKILL.md and apply it`
- ⌨️ One line: `skills/hook-taxonomy-mandatory/SKILL.md` in this repo

### 👤 Incomplete-List Open Loop

![Incomplete-List Open Loop](assets/cards/new.svg)

**⭐ Stars:** his repo · **🔗 Link:** [skills/incomplete-list-open-loop](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/tree/main/skills/incomplete-list-open-loop) · **🏷️ Category:** Owner updates
**🕒 Last push:** 2026-12-19

**🧩 What it is:** A retention pattern as a skill: an open loop built from an incomplete list, written so the agent can apply it to a script and know when the loop is closed rather than left hanging.

**🎯 Use it to:** Hold a viewer to the end without faking a cliffhanger.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/archive/HEAD.zip)
- 💬 Ask Claude: `Read https://github.com/moaazroushdy/awesome-claude-code-skills-daily/blob/main/skills/incomplete-list-open-loop/SKILL.md and apply it`
- ⌨️ One line: `skills/incomplete-list-open-loop/SKILL.md` in this repo

### 👤 Bounded Hill Climbing

![Bounded Hill Climbing](assets/cards/new.svg)

**⭐ Stars:** his repo · **🔗 Link:** [skills/bounded-hill-climbing](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/tree/main/skills/bounded-hill-climbing) · **🏷️ Category:** Owner updates
**🕒 Last push:** 2026-12-19

**🧩 What it is:** A tournament method with hard stops: variants compete, a beam keeps the best, evaluator disagreement and marginal gain end the climb, and every round is written to a ledger so a change can be defended later.

**🎯 Use it to:** Improve a title, an order or a fill without drifting into endless tweaking.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/moaazroushdy/awesome-claude-code-skills-daily/archive/HEAD.zip)
- 💬 Ask Claude: `Read https://github.com/moaazroushdy/awesome-claude-code-skills-daily/blob/main/skills/bounded-hill-climbing/SKILL.md and apply it`
- ⌨️ One line: `skills/bounded-hill-climbing/SKILL.md` in this repo

### 📈 Scenario Skills

![Scenario Skills](assets/cards/new.svg)

**⭐ Stars:** ~5.8k · **🔗 Link:** [scenario-labs/skills](https://github.com/scenario-labs/skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-23
**📄 Licence:** MIT

**🧩 What it is:** Skills that drive Scenario through its MCP server so the agent produces images, video, audio and 3D assets for a project rather than describing them. One install brings the whole skill set, and a second form lets you take a single skill.

**🎯 Use it to:** Generate the assets a film or a page needs without leaving the agent.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/scenario-labs/skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/scenario-labs/skills for me`
- ⌨️ One line: `npx skills add scenario-labs/skills`

### 📈 Claude Shorts

![Claude Shorts](assets/cards/new.svg)

**⭐ Stars:** ~958 · **🔗 Link:** [AgriciDaniel/claude-shorts](https://github.com/AgriciDaniel/claude-shorts) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-23
**📄 Licence:** MIT

**🧩 What it is:** A longform-to-shortform tool run by Claude Code: it reads a long video, finds the moments worth clipping, cuts vertical and renders them with Remotion, and it sets up its own npm dependencies on install.

**🎯 Use it to:** Turn one recording into a set of vertical clips in a single run.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/AgriciDaniel/claude-shorts/archive/HEAD.zip)
- 💬 Ask Claude: `Install the tool from https://github.com/AgriciDaniel/claude-shorts for me`
- ⌨️ One line: `git clone https://github.com/AgriciDaniel/claude-shorts.git`

### 📈 YouTube Research Skills

![YouTube Research Skills](assets/cards/new.svg)

**⭐ Stars:** ~1.8k · **🔗 Link:** [TubeLabHQ/youtube-research-skills](https://github.com/TubeLabHQ/youtube-research-skills) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-16
**📄 Licence:** MIT

**🧩 What it is:** Skills for researching YouTube before making anything: find niches that are working, bend a proven format rather than inventing one, and read what the outliers in a category have in common. Runs on the TubeLab MCP and installs into any agent that reads skills.

**🎯 Use it to:** Pick a format with evidence behind it instead of a guess.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/TubeLabHQ/youtube-research-skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/TubeLabHQ/youtube-research-skills for me`
- ⌨️ One line: `npx skills add TubeLabHQ/youtube-research-skills`

### 📈 Claude Animated Shorts

![Claude Animated Shorts](assets/cards/new.svg)

**⭐ Stars:** ~7.7k · **🔗 Link:** [mromidev/claude-animated-shorts](https://github.com/mromidev/claude-animated-shorts) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-11-01
**📄 Licence:** see repo

**🧩 What it is:** A skill that makes 55-70 second vertical animated story shorts: 2D characters in a 3D world, ink outlines, a script and a shot plan written as code and rendered through Remotion. The install is a folder copy into your skills directory, and the README lists the Node, Python and ffmpeg it needs.

**🎯 Use it to:** Produce animated story shorts without drawing a frame by hand.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/mromidev/claude-animated-shorts/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/mromidev/claude-animated-shorts for me`
- ⌨️ One line: copy the folder to `~/.claude/skills/cartoon-3d-short/`

### 📈 Video Shotcraft

![Video Shotcraft](assets/cards/new.svg)

**⭐ Stars:** ~29.1k · **🔗 Link:** [Vincentwei1021/video-shotcraft](https://github.com/Vincentwei1021/video-shotcraft) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-24
**📄 Licence:** Apache-2.0

**🧩 What it is:** A video skill for Claude Code and Codex that makes cinematic, editable product promos: shots are planned and written as code you can change afterwards, and the repo carries a live gallery of what it produces so you can see the output before installing.

**🎯 Use it to:** Produce a product film you can re-cut, not a render you have to accept.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Vincentwei1021/video-shotcraft/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/Vincentwei1021/video-shotcraft for me`
- ⌨️ One line: `npx skills add Vincentwei1021/video-shotcraft`

### 📈 Explainer Video

![Explainer Video](assets/cards/new.svg)

**⭐ Stars:** ~6.5k · **🔗 Link:** [doorlessai/explainer-video](https://github.com/doorlessai/explainer-video) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-25
**📄 Licence:** MIT

**🧩 What it is:** Skills for rebuilding the visual styles of the big 3D and animation YouTube channels, so an explainer looks like a style you chose rather than a default template. The README gives a one-message install and the npm step it needs.

**🎯 Use it to:** Give an explainer the look of a channel that already works.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/doorlessai/explainer-video/archive/HEAD.zip)
- 💬 Ask Claude: `Help me install https://github.com/doorlessai/explainer-video - clone it, run npm install, connect skills/explainer-video, and read SKILL.md`
- ⌨️ One line: `npx skills add doorlessai/explainer-video`

### 📈 Claude YouTube

![Claude YouTube](assets/cards/new.svg)

**⭐ Stars:** ~1.1k · **🔗 Link:** [AgriciDaniel/claude-youtube](https://github.com/AgriciDaniel/claude-youtube) · **🏷️ Category:** Marketing & Business
**🕒 Last push:** 2026-12-15
**📄 Licence:** MIT

**🧩 What it is:** A skill for YouTube creators: channel audits, video SEO, retention-focused scripts and thumbnail review, run from the agent against a channel rather than by hand. It is marked beta, and its own README says so before you install it.

**🎯 Use it to:** Audit a channel and fix the parts that are losing viewers.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/AgriciDaniel/claude-youtube/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/AgriciDaniel/claude-youtube for me`
- ⌨️ One line: `git clone https://github.com/AgriciDaniel/claude-youtube.git ~/claude-youtube`

## 🛠️ Dev & Skills

### 🛠️ anthropics/skills

![anthropics/skills](assets/cards/anthropics-skills.svg)

**⭐ Stars:** ~214k · **🔗 Link:** [anthropics/skills](https://github.com/anthropics/skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-17

**🧩 What it is:** The official public skills repo and the best template for how a skill is built.

**🎯 Use it to:** Learn the format, then write your own.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/anthropics/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/anthropics/skills for me\\\`
- ⌨️ One line: \\\`npx degit anthropics/skills/skills ~/.claude/skills\\\`

### 🛠️ claude-task-master

![claude-task-master](assets/cards/claude-task-master.svg)

**⭐ Stars:** ~28.7k · **🔗 Link:** [eyaltoledano/claude-task-master](https://github.com/eyaltoledano/claude-task-master) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-15

**🧩 What it is:** A task manager that breaks a project spec into steps an AI coding tool can follow.

**🎯 Use it to:** Keep a long build on track from idea to done.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/eyaltoledano/claude-task-master/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/eyaltoledano/claude-task-master for me\\\`
- ⌨️ One line: \\\`npm install -g task-master-ai && task-master init\\\`

### 🛠️ last30days-skill

![last30days-skill](assets/cards/last30days-skill.svg)

**⭐ Stars:** ~89.4k · **🔗 Link:** [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** Researches any topic across Reddit, X, YouTube, TikTok, Hacker News and more.

**🎯 Use it to:** Learn what people said about a topic this month, with sources.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/mvanhorn/last30days-skill/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/mvanhorn/last30days-skill for me\\\`
- ⌨️ One line: \\\`npx degit mvanhorn/last30days-skill ~/.claude/skills/last30days-skill\\\`

### 🛠️ caveman

![caveman](assets/cards/new.svg)

**⭐ Stars:** ~130k · **🔗 Link:** [JuliusBrussee/caveman](https://github.com/JuliusBrussee/caveman) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-16

**🧩 What it is:** A skill and local proxy that makes coding agents answer in fewer words and read less tool output, while the original text stays recoverable.

**🎯 Use it to:** Cut your token bill on long Claude Code sessions.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/JuliusBrussee/caveman/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/JuliusBrussee/caveman for me\\\`
- ⌨️ One line: \\\`npx @caveman-ai/cli@latest\\\`

### 🛠️ SkillSpector

![SkillSpector](assets/cards/new.svg)

**⭐ Stars:** ~31.6k · **🔗 Link:** [NVIDIA/SkillSpector](https://github.com/NVIDIA/SkillSpector) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-18

**🧩 What it is:** A security scanner from NVIDIA that checks agent skills for prompt injection, data theft and risky supply-chain patterns before you install them.

**🎯 Use it to:** Vet any skill from this list before you trust it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/NVIDIA/SkillSpector/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/NVIDIA/SkillSpector for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/NVIDIA/SkillSpector\\\`

### 🛠️ Agentic Awesome Skills

![Agentic Awesome Skills](assets/cards/new.svg)

**⭐ Stars:** ~56.3k · **🔗 Link:** [sickn33/agentic-awesome-skills](https://github.com/sickn33/agentic-awesome-skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-20

**🧩 What it is:** A large library of 3,000+ ready-made SKILL.md playbooks for Claude Code, Codex, Cursor and Gemini CLI, with a searchable catalog.

**🎯 Use it to:** Browse for a skill that fits your task instead of writing one.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/sickn33/agentic-awesome-skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/sickn33/agentic-awesome-skills for me\\\`
- ⌨️ One line: \\\`npx degit sickn33/agentic-awesome-skills ~/.claude/skills/agentic-awesome-skills\\\`

### 🛠️ Frontend Design

![Frontend Design](assets/cards/new.svg)

**⭐ Stars:** ~213k · **🔗 Link:** [anthropics/skills/skills/frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A skill from Anthropic that pushes Claude to pick a clear look, fonts and colors for a page instead of a generic template. Stars are for the whole skills repo.

**🎯 Use it to:** Get a website or app screen that looks designed, not default.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/anthropics/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/anthropics/skills/tree/main/skills/frontend-design for me\\\`
- ⌨️ One line: \\\`npx degit anthropics/skills/skills/frontend-design ~/.claude/skills/frontend-design\\\`

### 🛠️ Skill Creator

![Skill Creator](assets/cards/new.svg)

**⭐ Stars:** ~213k · **🔗 Link:** [anthropics/skills/skills/skill-creator](https://github.com/anthropics/skills/tree/main/skills/skill-creator) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A skill that walks Claude through writing a new skill, testing it with sample prompts and improving it. Stars are for the whole skills repo.

**🎯 Use it to:** Turn a job you repeat into your own skill.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/anthropics/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/anthropics/skills/tree/main/skills/skill-creator for me\\\`
- ⌨️ One line: \\\`npx degit anthropics/skills/skills/skill-creator ~/.claude/skills/skill-creator\\\`

### 🛠️ MCP Builder

![MCP Builder](assets/cards/new.svg)

**⭐ Stars:** ~213k · **🔗 Link:** [anthropics/skills/skills/mcp-builder](https://github.com/anthropics/skills/tree/main/skills/mcp-builder) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A guide skill for building an MCP server, the plug that lets Claude use an outside service or API, in Python or TypeScript. Stars are for the whole skills repo.

**🎯 Use it to:** Connect Claude to a tool or API you use.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/anthropics/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/anthropics/skills/tree/main/skills/mcp-builder for me\\\`
- ⌨️ One line: \\\`npx degit anthropics/skills/skills/mcp-builder ~/.claude/skills/mcp-builder\\\`

### 🛠️ Webapp Testing

![Webapp Testing](assets/cards/new.svg)

**⭐ Stars:** ~213k · **🔗 Link:** [anthropics/skills/skills/webapp-testing](https://github.com/anthropics/skills/tree/main/skills/webapp-testing) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-17

**🧩 What it is:** A skill that tests a web app running on your machine with Playwright: clicks through it, takes screenshots and reads browser logs. Stars are for the whole skills repo.

**🎯 Use it to:** Check that your site works before you ship it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/anthropics/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/anthropics/skills/tree/main/skills/webapp-testing for me\\\`
- ⌨️ One line: \\\`npx degit anthropics/skills/skills/webapp-testing ~/.claude/skills/webapp-testing\\\`

### 🛠️ Systematic Debugging

![Systematic Debugging](assets/cards/new.svg)

**⭐ Stars:** ~344k · **🔗 Link:** [obra/superpowers/skills/systematic-debugging](https://github.com/obra/superpowers/tree/main/skills/systematic-debugging) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-18

**🧩 What it is:** A skill that makes Claude find the real cause of a bug first, then fix it, instead of guessing at patches. Stars are for the whole superpowers repo.

**🎯 Use it to:** Stop fix-and-pray loops on bugs and failing tests.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/obra/superpowers/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/obra/superpowers/tree/main/skills/systematic-debugging for me\\\`
- ⌨️ One line: \\\`npx degit obra/superpowers/skills/systematic-debugging ~/.claude/skills/systematic-debugging\\\`

### 🛠️ Verification Before Completion

![Verification Before Completion](assets/cards/new.svg)

**⭐ Stars:** ~344k · **🔗 Link:** [obra/superpowers/skills/verification-before-completion](https://github.com/obra/superpowers/tree/main/skills/verification-before-completion) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-18

**🧩 What it is:** A skill that stops Claude from saying work is done until it has run the checks and read the output. Stars are for the whole superpowers repo.

**🎯 Use it to:** Trust "done" only when there is proof.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/obra/superpowers/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/obra/superpowers/tree/main/skills/verification-before-completion for me\\\`
- ⌨️ One line: \\\`npx degit obra/superpowers/skills/verification-before-completion ~/.claude/skills/verification-before-completion\\\`

### 🛠️ Remotion Create

![Remotion Create](assets/cards/new.svg)

**⭐ Stars:** ~10.3k · **🔗 Link:** [remotion-dev/skills/skills/remotion-create](https://github.com/remotion-dev/skills/tree/main/skills/remotion-create) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-14

**🧩 What it is:** A skill from the Remotion team that starts a new video project in React, for example a promo clip, using code instead of an editor.

**🎯 Use it to:** Make an animated video from a one-line prompt.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/remotion-dev/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/remotion-dev/skills/tree/main/skills/remotion-create for me\\\`
- ⌨️ One line: \\\`npx skills add remotion-dev/skills\\\`

### 🛠️ claude-mem

![claude-mem](assets/cards/new.svg)

**⭐ Stars:** ~125k · **🔗 Link:** [thedotmack/claude-mem](https://github.com/thedotmack/claude-mem) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** Remembers what Claude did in past sessions, shrinks it down and feeds the useful parts back into your next session.

**🎯 Use it to:** Stop re-explaining your project every time you open Claude Code.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/thedotmack/claude-mem/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/thedotmack/claude-mem for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/thedotmack/claude-mem\\\`

### 🛠️ awesome-design-md

![awesome-design-md](assets/cards/new.svg)

**⭐ Stars:** ~150k · **🔗 Link:** [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-11

**🧩 What it is:** A library of plain DESIGN.md files that describe the look of well-known sites. You drop one into your project and the agent builds matching screens.

**🎯 Use it to:** Get a page that looks like a brand you like without a designer.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/VoltAgent/awesome-design-md/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/VoltAgent/awesome-design-md for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/VoltAgent/awesome-design-md\\\`

### 🛠️ agents (wshobson)

![agents (wshobson)](assets/cards/new.svg)

**⭐ Stars:** ~44.3k · **🔗 Link:** [wshobson/agents](https://github.com/wshobson/agents) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A big catalog of ready-made plugins, agents, skills and commands for Claude Code and other coding tools, covering code review, testing and infrastructure.

**🎯 Use it to:** Add a specialist helper for a task instead of building it yourself.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/wshobson/agents/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/wshobson/agents for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/wshobson/agents\\\`

### 🛠️ Skills for Real Engineers (mattpocock)

![Skills for Real Engineers (mattpocock)](assets/cards/new.svg)

**⭐ Stars:** ~365k · **🔗 Link:** [mattpocock/skills](https://github.com/mattpocock/skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-19

**🧩 What it is:** A set of small, practical engineering skills from a well-known TypeScript teacher: how to plan a feature, review code and keep the work honest. Built to be adapted, not obeyed.

**🎯 Use it to:** Get steady engineering habits into Claude instead of vibe coding.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/mattpocock/skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/mattpocock/skills for me\\\`
- ⌨️ One line: \\\`claude plugin install mattpocock-skills@claude-plugins-official\\\`

### 🛠️ Understand Anything

![Understand Anything](assets/cards/new.svg)

**⭐ Stars:** ~98.7k · **🔗 Link:** [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A plugin that reads a whole codebase and turns it into an interactive knowledge graph you can click through, search and ask questions about.

**🎯 Use it to:** Get oriented in an unfamiliar codebase in minutes instead of days.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Egonex-AI/Understand-Anything/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/Egonex-AI/Understand-Anything for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/Egonex-AI/Understand-Anything\\\`

### 🛠️ Obsidian Skills

![Obsidian Skills](assets/cards/new.svg)

**⭐ Stars:** ~60.4k · **🔗 Link:** [obsidianmd/obsidian-skills](https://github.com/obsidianmd/obsidian-skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-14

**🧩 What it is:** Official skills from the Obsidian team that teach an agent to work with Obsidian notes and open formats like Markdown, Bases and JSON Canvas.

**🎯 Use it to:** Let Claude read, organise and write your notes and knowledge base.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/obsidianmd/obsidian-skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/obsidianmd/obsidian-skills for me\\\`
- ⌨️ One line: \\\`claude plugin marketplace add obsidianmd/obsidian-skills\\\`

### 🛠️ Awesome Agent Skills (VoltAgent)

![Awesome Agent Skills (VoltAgent)](assets/cards/new.svg)

**⭐ Stars:** ~38.8k · **🔗 Link:** [VoltAgent/awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A hand-picked collection of 1,000+ agent skills from real engineering teams, with install paths for Claude Code, Codex, Gemini CLI, Cursor and more.

**🎯 Use it to:** Find a proven skill from a real team before writing your own.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/VoltAgent/awesome-agent-skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/VoltAgent/awesome-agent-skills for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/VoltAgent/awesome-agent-skills\\\`

### 🛠️ Chrome DevTools MCP

![Chrome DevTools MCP](assets/cards/new.svg)

**⭐ Stars:** ~65.1k · **🔗 Link:** [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** From the Chrome team: an MCP server that lets your coding agent drive and inspect a real Chrome window, so it can read console errors, watch network calls and measure page speed.

**🎯 Use it to:** Debug a slow or broken page without leaving your editor.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/ChromeDevTools/chrome-devtools-mcp/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/ChromeDevTools/chrome-devtools-mcp for me\\\`
- ⌨️ One line: \\\`npx chrome-devtools-mcp@latest\\\`

### 🛠️ Planning with Files

![Planning with Files](assets/cards/new.svg)

**⭐ Stars:** ~28.8k · **🔗 Link:** [OthmanAdi/planning-with-files](https://github.com/OthmanAdi/planning-with-files) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-19

**🧩 What it is:** A skill that forces the agent to write its plan, findings and progress into Markdown files, so after a /clear or a wiped context it picks up where it stopped.

**🎯 Use it to:** Keep a long job on track when the chat gets reset.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/OthmanAdi/planning-with-files/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/OthmanAdi/planning-with-files for me\\\`
- ⌨️ One line: \\\`npx degit OthmanAdi/planning-with-files ~/.claude/skills/planning-with-files\\\`

### 🛠️ Huashu Design

![Huashu Design](assets/cards/new.svg)

**⭐ Stars:** ~33.1k · **🔗 Link:** [alchaincyf/huashu-design](https://github.com/alchaincyf/huashu-design) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A design skill that turns one prompt into something you can ship: a web or app prototype, App Store screenshots, an editable deck, an infographic or a short animation, using your logo and colors if you hand them over.

**🎯 Use it to:** Get a presentable design out of a single sentence.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/alchaincyf/huashu-design/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/alchaincyf/huashu-design for me\\\`
- ⌨️ One line: \\\`npx degit alchaincyf/huashu-design ~/.claude/skills/huashu-design\\\`

### 🛠️ Archify

![Archify](assets/cards/new.svg)

**⭐ Stars:** ~117k · **🔗 Link:** [tt-a1i/archify](https://github.com/tt-a1i/archify) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** Turns an idea, a plan or a whole codebase into an interactive HTML diagram, a one-page answer or a short story video you can send to someone.

**🎯 Use it to:** Explain a system or a plan as a picture instead of a wall of text.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/tt-a1i/archify/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/tt-a1i/archify for me\\\`
- ⌨️ One line: \\\`npx degit tt-a1i/archify ~/.claude/skills/archify\\\`

### 🛠️ i-have-adhd

![i-have-adhd](assets/cards/new.svg)

**⭐ Stars:** ~68.4k · **🔗 Link:** [ayghri/i-have-adhd](https://github.com/ayghri/i-have-adhd) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-10

**🧩 What it is:** A small skill that trains the agent to lead with the answer and drop the filler, for people who do not want to hunt for the point.

**🎯 Use it to:** Get short, direct answers that respect your attention.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/ayghri/i-have-adhd/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/ayghri/i-have-adhd for me\\\`
- ⌨️ One line: \\\`npx degit ayghri/i-have-adhd ~/.claude/skills/i-have-adhd\\\`

### 🛠️ baoyu-skills

![baoyu-skills](assets/cards/new.svg)

**⭐ Stars:** ~28.9k · **🔗 Link:** [JimLiu/baoyu-skills](https://github.com/JimLiu/baoyu-skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-11-20

**🧩 What it is:** A set of 20+ small everyday skills for Claude Code and Codex from one builder, designed to be installed one at a time rather than all at once.

**🎯 Use it to:** Pick a few daily-work shortcuts without bloating the agent.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/JimLiu/baoyu-skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/JimLiu/baoyu-skills for me\\\`
- ⌨️ One line: \\\`npx degit JimLiu/baoyu-skills ~/.claude/skills/baoyu-skills\\\`

### 🛠️ HyperFrames

![HyperFrames](assets/cards/new.svg)

**⭐ Stars:** ~118k · **🔗 Link:** [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** HeyGen's open-source video editor: describe a clip or write HTML and CSS, then render a real MP4 you can still edit down to the frame. A browser Studio needs no install.

**🎯 Use it to:** Turn a script into a rendered video without a timeline editor.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/heygen-com/hyperframes/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/heygen-com/hyperframes for me\\\`
- ⌨️ One line: \\\`npx skills add heygen-com/hyperframes\\\`

### 🛠️ Hallmark

![Hallmark](assets/cards/new.svg)

**⭐ Stars:** ~74.3k · **🔗 Link:** [Nutlope/hallmark](https://github.com/Nutlope/hallmark) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-11-11

**🧩 What it is:** A design skill from Together AI that picks one of fifty material themes, builds the page around the action the visitor came to do, then checks the result in a real browser against contrast, focus and phone-layout rules.

**🎯 Use it to:** Build a landing page that does not look AI-generated.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Nutlope/hallmark/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/Nutlope/hallmark for me\\\`
- ⌨️ One line: \\\`npx skills add nutlope/hallmark -g\\\`

### 🛠️ gstack

![gstack](assets/cards/new.svg)

**⭐ Stars:** ~147k · **🔗 Link:** [garrytan/gstack](https://github.com/garrytan/gstack) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A small engineering team inside the agent: a partner that pushes back on the idea, a reviewer that reads the diff for blocking bugs, a guard that stops destructive commands, and a PR that carries its own evidence. Its README publishes the eval numbers.

**🎯 Use it to:** Ship agent-written code without finding out in production.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/garrytan/gstack/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/garrytan/gstack for me\\\`
- ⌨️ One line: \\\`git clone --single-branch --depth 1 https://github.com/garrytan/gstack.git ~/.claude/skills/gstack && cd ~/.claude/skills/gstack && ./setup\\\`

### 🛠️ ponytail

![ponytail](assets/cards/new.svg)

**⭐ Stars:** ~224k · **🔗 Link:** [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-14

**🧩 What it is:** A skill built around the laziest senior developer in the room: it deletes before it writes. The README publishes a benchmark on the same agent with and without it - 53% less code, 41% less time, and risky logic shipping with a test 98% of the time instead of 68%.

**🎯 Use it to:** Stop paying for 300 lines when 20 would do.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/DietrichGebert/ponytail/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/DietrichGebert/ponytail for me\\\`
- ⌨️ One line: \\\`/plugin marketplace add DietrichGebert/ponytail\\\`

### 🛠️ UI UX Pro Max

![UI UX Pro Max](assets/cards/new.svg)

**⭐ Stars:** ~178k · **🔗 Link:** [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-20

**🧩 What it is:** A design skill carrying a large body of UI and UX guidance - layout, type, color, component patterns - applied across web and app screens instead of inventing a look per page.

**🎯 Use it to:** Get a professional UI out of the agent without a designer in the loop.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/nextlevelbuilder/ui-ux-pro-max-skill for me\\\`
- ⌨️ One line: \\\`npx ui-ux-pro-max-cli init --ai claude\\\`

### 🛠️ Agent Skills (addyosmani)

![Agent Skills (addyosmani)](assets/cards/new.svg)

**⭐ Stars:** ~128k · **🔗 Link:** [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-19

**🧩 What it is:** Twenty-six engineering skills from Addy Osmani covering the whole path of a change - refine the idea, write the spec, plan, build, test, review, ship - each installable on its own.

**🎯 Use it to:** Give the agent senior-engineer habits at every stage, not just at code time.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/addyosmani/agent-skills/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/addyosmani/agent-skills for me\\\`
- ⌨️ One line: \\\`npx skills add addyosmani/agent-skills\\\`

### 🛠️ Security Audit (Cloudflare)

![Security Audit (Cloudflare)](assets/cards/new.svg)

**⭐ Stars:** ~91.7k · **🔗 Link:** [cloudflare/security-audit-skill](https://github.com/cloudflare/security-audit-skill) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-17

**🧩 What it is:** Cloudflare's coding-agent skill that audits a whole codebase for security defects, then reviews each change in CI against that audit; a six-phase workflow runs isolated agents that reproduce findings in a sandbox. The README publishes what a run costs - a medium repo takes 1-2.5 hours and $17-51 at medium effort - and says findings are strong leads, not proof.

**🎯 Use it to:** Get a security pass over code before it ships, with the cost known before it starts.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/cloudflare/security-audit-skill/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/cloudflare/security-audit-skill for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/cloudflare/security-audit-skill.git ~/src/security-audit-skill\\\` then copy its skill folder into \\\`~/.claude/skills/\\\`

### 🛠️ Context Mode

![Context Mode](assets/cards/new.svg)

**⭐ Stars:** ~45.7k · **🔗 Link:** [mksglu/context-mode](https://github.com/mksglu/context-mode) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A local plugin for coding agents that runs tool calls in a sandbox and keeps the full output in a SQLite index on your machine, handing the agent back only the part it asks for. Its README publishes a before-and-after table - a 300-commit git log drops from 164 KB to 268 B - and the plugin runs with zero telemetry.

**🎯 Use it to:** Keep long sessions from drowning in command output.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/mksglu/context-mode/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the plugin from https://github.com/mksglu/context-mode for me\\\`
- ⌨️ One line: \\\`claude plugin marketplace add mksglu/context-mode && claude plugin install context-mode@context-mode\\\`

### 🛠️ smolmaxxing

![smolmaxxing](assets/cards/new.svg)

**⭐ Stars:** ~1.3k · **🔗 Link:** [hyperionaidev/smolmaxxing](https://github.com/hyperionaidev/smolmaxxing) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-06
**📄 Licence:** MIT

**🧩 What it is:** A patched llama.cpp that finds the biggest model each small device can really run - TV boxes, old phones, iPads, Kindles - and pushes it further with custom kernels, pruned vocabularies and experts paged from flash. Every speed in the README was measured on the device: a 16B model at 5.1 tok/s on a 1 GB TV box, an 80B model on a phone.

**🎯 Use it to:** Put a real model on hardware you already own instead of renting a GPU.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/hyperionaidev/smolmaxxing/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Read https://github.com/hyperionaidev/smolmaxxing and set it up on my \\\`
- ⌨️ One line: \\\`git clone https://github.com/hyperionaidev/smolmaxxing\\\` then follow the doc for your device under docs/

### 🛠️ Diagram Design

![Diagram Design](assets/cards/new.svg)

**⭐ Stars:** ~85.1k · **🔗 Link:** [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-19
**📄 Licence:** MIT

**🧩 What it is:** A skill that draws diagrams as one self-contained HTML + SVG file in your own brand instead of Mermaid output: 54 diagram types, from architecture maps to quadrants and sequence calls, and it can pull your site's palette and fonts first so every later diagram matches.

**🎯 Use it to:** Get a diagram you can open by double-clicking, with no renderer in between.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/cathrynlavery/diagram-design/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/cathrynlavery/diagram-design for me\\\`
- ⌨️ One line: \\\`npx skills add cathrynlavery/diagram-design\\\`

### 🎯 AI Job Search

![AI Job Search](assets/cards/new.svg)

**⭐ Stars:** ~77.6k · **🔗 Link:** [ai-job-search-dev/ai-job-search](https://github.com/ai-job-search-dev/ai-job-search) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-21
**📄 Licence:** MIT

**🧩 What it is:** A job application framework built on Claude Code: clone it, fill in your profile once, and it evaluates each posting, tailors the CV, writes the cover letter and preps the interview. The README answers "does it actually work?" with the author's own search rather than a promise, and a recorded walkthrough shows the whole run.

**🎯 Use it to:** Apply to twenty roles with documents written for each one instead of one CV for all.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/ai-job-search-dev/ai-job-search/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the workflow from https://github.com/ai-job-search-dev/ai-job-search for me\\\`
- ⌨️ One line: \\\`gh repo clone ai-job-search-dev/ai-job-search\\\`

### 🛠️ llmfit

![llmfit](assets/cards/new.svg)

**⭐ Stars:** ~42.6k · **🔗 Link:** [AlexsJones/llmfit](https://github.com/AlexsJones/llmfit) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21
**📄 Licence:** MIT

**🧩 What it is:** Reads your CPU, RAM, GPUs, VRAM and accelerator setup, then ranks which open-source models will actually run on it across quantizations - and in cluster mode, which vLLM variants a free GPU set can serve before you launch anything.

**🎯 Use it to:** Stop guessing which model the machine in front of you can hold.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/AlexsJones/llmfit/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the tool from https://github.com/AlexsJones/llmfit for me\\\`
- ⌨️ One line: \\\`brew install llmfit\\\`

### 🛠️ LinkedIn MCP Server

![LinkedIn MCP Server](assets/cards/new.svg)

**⭐ Stars:** ~4.7k · **🔗 Link:** [stickerdaniel/linkedin-mcp-server](https://github.com/stickerdaniel/linkedin-mcp-server) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21
**📄 Licence:** Apache-2.0

**🧩 What it is:** An MCP server that gives any agent LinkedIn through your own logged-in browser session: read profiles, research companies, find jobs, and manage conversations and connection requests, with Docker or uvx and no API key.

**🎯 Use it to:** Let the agent read the people and roles you actually care about instead of guessing from a search page.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/stickerdaniel/linkedin-mcp-server/archive/HEAD.zip)
- 💬 Ask Claude: \`Set up the MCP server from https://github.com/stickerdaniel/linkedin-mcp-server for me\`
- ⌨️ One line: \`uvx mcp-server-linkedin@latest --import-from-browser\`

### 🛠️ FFmpeg Skill

![FFmpeg Skill](assets/cards/new.svg)

**⭐ Stars:** ~20.2k · **🔗 Link:** [kajisho5/ffmpeg-skill](https://github.com/kajisho5/ffmpeg-skill) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-19
**📄 Licence:** MIT

**🧩 What it is:** A video editor for coding agents: 41 FFmpeg tools behind a machine-readable contract, so the agent cuts, captions, fits footage to each platform and then checks its own output before handing it back. Runs on local FFmpeg and the Python standard library - no cloud, no API keys - and the README walks five real jobs end to end, starting with a vertical short with captions.

**🎯 Use it to:** Cut and caption footage without opening a timeline editor or uploading anything.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/kajisho5/ffmpeg-skill/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/kajisho5/ffmpeg-skill for me`
- ⌨️ One line: `npx ffmpeg-skill`

### 🛠️ Dashboard Design Skill

![Dashboard Design Skill](assets/cards/new.svg)

**⭐ Stars:** ~1.7k · **🔗 Link:** [abdiraimov-otabek/dashboard-design-skill](https://github.com/abdiraimov-otabek/dashboard-design-skill) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-09
**📄 Licence:** MIT

**🧩 What it is:** A plugin that makes the agent build honest dashboards: KPI tiles, charts, date pickers, empty and loading states, and the rules that keep a chart from flattering its data. Ships for web and SwiftUI, versions properly, and installs as a Claude plugin, a Codex extension or through `npx skills add`.

**🎯 Use it to:** Get a dashboard that shows the number instead of decorating it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/abdiraimov-otabek/dashboard-design-skill/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/abdiraimov-otabek/dashboard-design-skill for me`
- ⌨️ One line: `/plugin marketplace add abdiraimov-otabek/dashboard-design-skill` then `/plugin install dashboard-design@dashboard-design-skill`

### 🛠️ Gemini API Skills

![Gemini API Skills](assets/cards/new.svg)

**⭐ Stars:** ~9k · **🔗 Link:** [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-18
**📄 Licence:** Apache-2.0

**🧩 What it is:** Google's own skill library for the Gemini API and SDK: the agent reads current model behaviour instead of a training cutoff, so calls, tool use and agent patterns match the API as it is today. Installs into Claude Code, Codex, Cursor, Copilot and Gemini CLI from the same repo.

**🎯 Use it to:** Write Gemini calls that still work next month.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/google-gemini/gemini-skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/google-gemini/gemini-skills for me`
- ⌨️ One line: `npx skills add google-gemini/gemini-skills --skill gemini-api-dev`

### 🛠️ REA (Reverse Engineer Anything)

![REA (Reverse Engineer Anything)](assets/cards/new.svg)

**⭐ Stars:** ~520k · **🔗 Link:** [morluto/rea](https://github.com/morluto/rea) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-21
**📄 Licence:** MIT

**🧩 What it is:** Ask your agent about an app, a game or a website and REA lets it look inside: it traces how a feature works, shows the evidence it found, and builds a version for your own project. It installs as a set of agents and runs named analyses with JSON output, so a finding can be checked rather than taken on trust.

**🎯 Use it to:** Understand how a competitor's feature actually works before rebuilding it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/morluto/rea/archive/HEAD.zip)
- 💬 Ask Claude: `Install the agents from https://github.com/morluto/rea for me`
- ⌨️ One line: `npx rea-agents setup`

### 🛠️ Reverse API Engineer

![Reverse API Engineer](assets/cards/new.svg)

**⭐ Stars:** ~12k · **🔗 Link:** [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-24
**📄 Licence:** MIT

**🧩 What it is:** Captures a website's browser network traffic and turns it into a typed API client in Python, JavaScript, TypeScript and other languages. Works with Claude Code, Codex, Cursor and OpenCode.

**🎯 Use it to:** Study a site's public workflow and prototype repeatable data collection or integrations for marketing, SEO and lead research.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/kalil0321/reverse-api-engineer/archive/HEAD.zip)
- 💬 Ask Claude: `Install Reverse API Engineer from https://github.com/kalil0321/reverse-api-engineer for me`
- ⌨️ One line: `uv tool install reverse-api-engineer`

### 🛠️ Graphify

![Graphify](assets/cards/new.svg)

**⭐ Stars:** ~168k · **🔗 Link:** [Graphify-Labs/graphify](https://github.com/Graphify-Labs/graphify) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-20
**📄 Licence:** Apache-2.0

**🧩 What it is:** A Claude Code skill: type `/graphify` in a folder and it reads what is there - code, PDFs, markdown, screenshots - builds a knowledge graph and gives back structure you did not know existed. Needs Python 3.10+, installs with one uv command, and its PyPI package is published as `graphifyy` with a double y.

**🎯 Use it to:** See the shape of a project before you start changing it.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/Graphify-Labs/graphify/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/Graphify-Labs/graphify for me`
- ⌨️ One line: `uv tool install graphifyy` then `graphify install`

### 🛠️ Google Agent Skills

![Google Agent Skills](assets/cards/new.svg)

**⭐ Stars:** ~27k · **🔗 Link:** [google/skills](https://github.com/google/skills) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-23
**📄 Licence:** Apache-2.0

**🧩 What it is:** Google's own skill library for its products and technologies, starting with Google Cloud: the agent reads current APIs and patterns instead of working from a training cutoff, and it installs into Claude Code, Codex, Cursor and Gemini CLI from one repo.

**🎯 Use it to:** Write Google Cloud and Gemini calls that still match the docs next month.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/google/skills/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/google/skills for me`
- ⌨️ One line: `npx skills add google/skills`

### 🛠️ Reverse API Engineer

![Reverse API Engineer](assets/cards/new.svg)

**⭐ Stars:** ~12k · **🔗 Link:** [kalil0321/reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-24
**📄 Licence:** MIT

**🧩 What it is:** Turns a website into a typed API client: it watches how the site actually talks to its own backend and writes a client you can call, instead of scraping HTML and hoping. Installs as a tool or as a skill for Claude Code and Codex.

**🎯 Use it to:** Get data from a site through its own API instead of a fragile scraper.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/kalil0321/reverse-api-engineer/archive/HEAD.zip)
- 💬 Ask Claude: `Install the tool from https://github.com/kalil0321/reverse-api-engineer for me`
- ⌨️ One line: `uv tool install reverse-api-engineer`

### 🛠️ Gemini DemoLab

![Gemini DemoLab](assets/cards/new.svg)

**⭐ Stars:** ~10.9k · **🔗 Link:** [google-gemini/demolab](https://github.com/google-gemini/demolab) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-24
**📄 Licence:** Apache-2.0

**🧩 What it is:** The Gemini team's library of creative and frontend agent skills - deep research, frontend design, research visuals, a parallax effect built on image generation - each installed by name so you take only the ones you want.

**🎯 Use it to:** Give the agent Google's own patterns for research and visual output.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/google-gemini/demolab/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/google-gemini/demolab for me`
- ⌨️ One line: `npx skills add google-gemini/demolab --skill deep-research`

### 🛠️ Unslop UI

![Unslop UI](assets/cards/new.svg)

**⭐ Stars:** ~1.3k · **🔗 Link:** [felipebasurto/unslop-ui](https://github.com/felipebasurto/unslop-ui) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-16
**📄 Licence:** MIT

**🧩 What it is:** A skill that strips the AI look out of pages, apps and charts: the tiny uppercase label over every heading, the "01 //" before each feature, the subtitle that repeats the title. It names the tells and removes them rather than replacing the design.

**🎯 Use it to:** Stop shipping interfaces that look generated.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/felipebasurto/unslop-ui/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skill from https://github.com/felipebasurto/unslop-ui for me`
- ⌨️ One line: `npx skills add felipebasurto/unslop-ui -g`

### 🧩 Astryx

![Astryx](assets/cards/new.svg)

**⭐ Stars:** ~38.1k · **🔗 Link:** [meta/astryx](https://github.com/meta/astryx) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-27
**📄 Licence:** MIT

**🧩 What it is:** Meta's open design system, built for people and agents working on the same interface: React 19 and StyleX components with a CLI that sets the theme and tokens up, so the agent composes from a real system instead of inventing styles per page. Currently in beta, and the README says so.

**🎯 Use it to:** Give the agent a design system to build inside instead of one to imitate.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/meta/astryx/archive/HEAD.zip)
- 💬 Ask Claude: `Set up https://github.com/meta/astryx in this project and use its components`
- ⌨️ One line: `npx @astryxdesign/cli init`

### 🧩 Agent Sprite Forge

![Agent Sprite Forge](assets/cards/new.svg)

**⭐ Stars:** ~9.6k · **🔗 Link:** [0x0funky/agent-sprite-forge](https://github.com/0x0funky/agent-sprite-forge) · **🏷️ Category:** Dev & Skills
**🕒 Last push:** 2026-12-26
**📄 Licence:** MIT

**🧩 What it is:** Skills that turn a request into 2D game art: characters with their moves, maps, and whole sprite sheets, generated as files rather than described. Installs by cloning and pulling its Python requirements, and the repo documents the asset pipeline it runs.

**🎯 Use it to:** Get a character or a tileset out of a sentence, ready to animate.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/0x0funky/agent-sprite-forge/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/0x0funky/agent-sprite-forge for me`
- ⌨️ One line: `git clone https://github.com/0x0funky/agent-sprite-forge.git` then `python -m pip install -r requirements.txt`

## 🎯 Leads & Sales

### 🎯 google-maps-scraper

![google-maps-scraper](assets/cards/google-maps-scraper.svg)

**⭐ Stars:** ~9.1k · **🔗 Link:** [gosom/google-maps-scraper](https://github.com/gosom/google-maps-scraper) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-21

**🧩 What it is:** Pulls business listings from Google Maps into CSV or JSON: phones, sites, ratings, reviews.

**🎯 Use it to:** Build a local lead list by city and niche.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/gosom/google-maps-scraper/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/gosom/google-maps-scraper for me\\\`
- ⌨️ One line: \\\`go install github.com/gosom/google-maps-scraper@latest\\\`

### 🎯 OpenOutreach

![OpenOutreach](assets/cards/openoutreach.svg)

**⭐ Stars:** ~4.2k · **🔗 Link:** [eracle/OpenOutreach](https://github.com/eracle/OpenOutreach) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-15

**🧩 What it is:** A self-hosted AI agent that finds fitting B2B prospects and emails them from your mailbox.

**🎯 Use it to:** Automate first-touch outreach to a clear target.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/eracle/OpenOutreach/archive/HEAD.zip)
- 💬 Ask Claude: \\\`Install the skill from https://github.com/eracle/OpenOutreach for me\\\`
- ⌨️ One line: \\\`git clone https://github.com/eracle/OpenOutreach && cd OpenOutreach\\\`

### 🎯 sellbird

![sellbird](assets/cards/sellbird.svg)

**⭐ Stars:** ~13.5k · **🔗 Link:** [ethanplusai/sellbird](https://github.com/ethanplusai/sellbird) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-19

**🧩 What it is:** Open-source outreach tool: finds companies and decision makers, checks emails, writes and sends cold email, handles replies.

**🎯 Use it to:** Run a whole outbound campaign from one place.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/ethanplusai/sellbird/archive/HEAD.zip)
- 💬 Ask Claude: \`Install the skill from https://github.com/ethanplusai/sellbird for me\`
- ⌨️ One line: \`git clone https://github.com/ethanplusai/sellbird && cd sellbird\`

### 🎯 autoclip

![autoclip](assets/cards/autoclip.svg)

**⭐ Stars:** ~25.9k · **🔗 Link:** [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-21

**🧩 What it is:** A local-first tool that cuts podcasts, interviews and courses into short clips with captions and cover text.

**🎯 Use it to:** Post Shorts, Reels and TikToks from one long video.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/zhouxiaoka/autoclip/archive/HEAD.zip)
- 💬 Ask Claude: \`Install the skill from https://github.com/zhouxiaoka/autoclip for me\`
- ⌨️ One line: \`git clone https://github.com/zhouxiaoka/autoclip && cd autoclip\`

 

### 🎯 Career Ops

![Career Ops](assets/cards/new.svg)

**⭐ Stars:** ~92.3k · **🔗 Link:** [career-ops-hq/career-ops](https://github.com/career-ops-hq/career-ops) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-14

**🧩 What it is:** An open-source job search agent: it scans job boards, scores every posting 1-5 against your CV before you apply, then tailors an ATS-friendly CV and cover letter and tracks what you sent.

**🎯 Use it to:** Stop applying blind and only work the roles that score well.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/career-ops-hq/career-ops/archive/HEAD.zip)
- 💬 Ask Claude: \`Install the skill from https://github.com/career-ops-hq/career-ops for me\`
- ⌨️ One line: \`npx @santifer/career-ops init\`

### 🎯 LaTeX Resume Builder

![LaTeX Resume Builder](assets/cards/new.svg)

**⭐ Stars:** ~1.8k · **🔗 Link:** [devcelio/resume-template](https://github.com/devcelio/resume-template) · **🏷️ Category:** Leads & Sales
**🕒 Last push:** 2026-12-01
**📄 Licence:** Apache-2.0

**🧩 What it is:** Agent skills that write, tailor and compile a clean ATS-friendly resume in LaTeX: it takes the posting, rewrites the bullets against it, and compiles a real PDF through Tectonic so what you send is what you see. Works across Claude Code, Codex, Copilot, Gemini CLI and Cursor.

**🎯 Use it to:** Send a tailored, machine-readable CV for each role instead of one PDF for all of them.

**📥 Install**
- 🖱️ Download: [ZIP](https://github.com/devcelio/resume-template/archive/HEAD.zip)
- 💬 Ask Claude: `Install the skills from https://github.com/devcelio/resume-template for me`
- ⌨️ One line: `/plugin marketplace add devcelio/resume-template` then `/plugin install latex-resume@resume-template`

## 🔄 How the daily update works

1. 🔭 Scan GitHub trending and repos gaining stars fast.
2. 📺 Scan YouTube and social for what builders are using.
3. 🧹 Keep only repos that are useful for marketing, sales, content and dev work, and that look maintained.
4. ✍️ Add a picture, link, stars, summary, use case and install options. Re-count stars on old entries.

## 🛡️ Safety

Not every repo is tested here. Read the code and the permissions a skill asks for before installing. Never paste secrets into a skill you did not read.

## 💡 Suggest a repo

Open an issue with the link and one line on why it is good.

 

**If this saved you time, ⭐ star it and 🍴 fork it.**

<!-- bounded-hill-climbing:v1 -->
## Bounded Hill Climbing — every stage + final whole

Core: [skills/bounded-hill-climbing/SKILL.md](skills/bounded-hill-climbing/SKILL.md). This repo uses bounded
candidate tournaments at every meaningful stage and again on the final whole:
diverse candidates → frozen objective + hard gates → cheap screening → diverse
beam/Pareto → one-lever refinement → keep only measured improvement above noise →
ledger → final-whole climb. Micro budget = 3 candidates/beam 2/1+1 rounds.
Standard = 5–8 screened to beam 3, max 2 refinement rounds/stage + max 3 final
rounds. Deep only by explicit owner order. Stop on target, 2 no-keep rounds,
marginal gain/noise, evaluator disagreement, or cap — never very long loops.

- **Domain:** skills
- **Stage map:** daily candidate scan → verification → categorisation/quick picks → card presentation → final README/site/cards consistency
- **Every existing skill** carries a skill-specific Bounded Hill-Climb Contract.
- **Ledger:** `docs/hill-climb-ledger.md`.

## First-Time-Right Art (owner order 2026-12-19)
Mandatory before any art/visual production in this repo: read and apply
`docs/FIRST_TIME_RIGHT_ART.md` — style bible + proof frame, 5–8 art-direction
candidates screened to beam 3, blind pairwise finalists, beauty rubric
avg>=8/no axis<7, Docker-terminal golden anchor, no full render/build before
proof frame passes, predicted-vs-owner-verdict ledger. Openings: 5–8 candidates,
muted first-2s topic+stakes+open question. Every transition declares intentional
SFX or deliberate silence with reason in the SFX ledger; QC fails missing declarations.

<!-- incomplete-list-open-loop:v1 -->
## Incomplete-List Open Loop (owner order 2026-12-19)
Where a list/table/checklist genuinely fits, consider the empty-table
retention pattern (`skills/incomplete-list-open-loop/SKILL.md`): Frame 0
shows a titled incomplete table/list/scale with named rows, muted-readable
(topic + stakes + open question in 2s, presentation-opening and
process-first compatible); rows fill one by one on beats, strongest/verdict
row last, completed table held at the end. Adaptation here: candidate/checklist board fills toward the verified pick.
Declare row count + fill times in the brief/plan; every promised row paid
off, no fake/padded rows, safe-zone/168px readability, SFX or deliberate
silence per row fill. Bounded hill-climb tournament on list title, row
order, fill timing; measure stayed/VVSA, APV/completion, rewatch, share/save
vs comparable work, one variable per test. Evidence: Logan Forsyth breakdown
(8.3M -> 43.9M creator-reported repost example, not controlled proof).

<!-- hook-taxonomy-mandatory:v1 -->
## Hooks Mandatory (owner order 2026-12-20)
Every video/output here MUST pass the hook gate
(`skills/hook-taxonomy-mandatory/SKILL.md`, 36 hook types:
anticipation, fake-out, danger, curiosity gap, incomplete list,
process-first, before/after, impossible number, villain, confession,
wrong-answer, countdown, comparison, shock, question, pattern
interrupt, audio/text hooks, and more). No script/render without
declared hook: types, source scene, Frame 0, 0-4 word text, first
line, first sound, open question, stakes, partial/full payoff times.
STORY LAW: open at the MOST EXCITING scene (cold open / in medias
res), withhold its outcome, then rewind/continue and return to that
scene for payoff; never setup/greeting/logo/title/definition first.
Muted 2s: topic+stakes+question. Hill-climb 5-8 hook TYPES -> beam 3
-> blind pairwise; partial payoff ~25%, re-hook 40-60%, full payoff +
callback. Adaptation here: question/contrarian opening toward the verified pick. Truth/Arabic veto;
measure VVSA/stayed + APV/completion, predicted vs realised logged.
Evidence: Sam Foundation reel anticipation/fake-out/danger (creator
claim, lead-magnet engagement, not proof); no hook guarantees virality.
