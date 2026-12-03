<p align="center"><img src="assets/banner.svg" alt="Best Claude Code Skills and AI Agent Repos, updated daily" width="100%"></p>
<p align="center"><img src="assets/typing.svg" alt="Ads, SEO, marketing, leads, video" width="100%"></p>
<p align="center">
<img src="https://img.shields.io/badge/updated-daily%2010%3A00-brightgreen" alt="updated daily">
<img src="https://img.shields.io/badge/Claude%20Code-skills-orange" alt="Claude Code skills">
<img src="https://img.shields.io/badge/PRs-welcome-blue" alt="PRs welcome">
</p>

# Best Claude Code Skills & AI Agent Repos (Updated Daily)

> A hand-picked, daily-refreshed shelf of the GitHub repos that make Claude Code and AI agents earn their keep: ads, SEO, marketing, lead generation, video, and dev workflow.

**Star this repo** so you can find it tomorrow. **Fork it** to keep your own shelf. A fresh batch of trending repos lands here every day at 10:00 AM (Cairo time).

## What you get

- One page instead of 40 open tabs. Every repo has a link, a two-line install, a plain-words summary, and a concrete use.
- Real star counts, so you can see what the crowd already trusts.
- Fresh picks daily, drawn from GitHub trending and what builders are talking about on YouTube and social.
- Sorted by the job you need done, not by hype.

## How to read an entry

Each repo has: **Link**, **Stars**, **Install (2 lines)**, **What it is**, **Use it to**.

> Install lines follow the usual pattern: clone, then copy the skill folder into `~/.claude/skills/`. Some repos ship their own plugin command instead. Check the repo's own README first, and read the code before you run anything. Skills can execute code on your machine.

<img src="assets/divider.svg" width="100%" alt="">


## Quick picks

| If you want to... | Start with |
|---|---|
| Fix and scale paid ads | claude-ads |
| Rank on Google | claude-seo |
| Write copy and pages that convert | marketingskills |
| Find local business leads | google-maps-scraper |
| Turn long videos into shorts | autoclip |
| See what's trending right now | last30days-skill |

<img src="assets/divider.svg" width="100%" alt="">


## Ads

### claude-ads
**Link:** https://github.com/AgriciDaniel/claude-ads | **Stars:** ~11.5k
```bash
git clone https://github.com/AgriciDaniel/claude-ads
cp -r claude-ads/* ~/.claude/skills/   # or follow the repo's install note
```
**What it is:** An ad-audit skill covering 12 platforms, including Google, Meta, YouTube, LinkedIn and TikTok. It checks an account against evidence and produces structured reports.
**Use it to:** Find wasted spend and weak creative before you raise your budget.

<img src="assets/divider.svg" width="100%" alt="">


## Marketing & Business

### marketingskills
**Link:** https://github.com/coreyhaines31/marketingskills | **Stars:** ~64k
```bash
git clone https://github.com/coreyhaines31/marketingskills
cp -r marketingskills/skills/* ~/.claude/skills/
```
**What it is:** A big pack of marketing skills: conversion work, copywriting, SEO, analytics and growth engineering.
**Use it to:** Draft landing pages, offers, emails and launch plans in one session.

### ColdIQ GTM Skills
**Link:** https://github.com/sachacoldiq/ColdIQ-s-GTM-Skills | **Stars:** ~300
```bash
git clone https://github.com/sachacoldiq/ColdIQ-s-GTM-Skills
cp -r ColdIQ-s-GTM-Skills/* ~/.claude/skills/
```
**What it is:** B2B selling kit: sales trigger lists, email templates, go-to-market plays and enrichment workflows.
**Use it to:** Build a cold outreach sequence aimed at companies.

### claude-seo
**Link:** https://github.com/AgriciDaniel/claude-seo | **Stars:** ~34k
```bash
git clone https://github.com/AgriciDaniel/claude-seo
cp -r claude-seo/* ~/.claude/skills/
```
**What it is:** An SEO skill with many sub-skills for technical checks, schema, local and international SEO, and reports.
**Use it to:** Audit your live site and get a ranked fix list.

### knowledge-work-plugins
**Link:** https://github.com/anthropics/knowledge-work-plugins | **Stars:** ~37k
```bash
git clone https://github.com/anthropics/knowledge-work-plugins
# add the plugin folder you want through Claude's plugin command
```
**What it is:** Anthropic's own plugins for office and knowledge work.
**Use it to:** Plan campaigns and write reports without leaving Claude.

<img src="assets/divider.svg" width="100%" alt="">


## Dev & Skills

### anthropics/skills
**Link:** https://github.com/anthropics/skills | **Stars:** ~204k
```bash
git clone https://github.com/anthropics/skills
cp -r skills/skills/* ~/.claude/skills/
```
**What it is:** The official public skills repo and the best template for how a skill is built.
**Use it to:** Learn the format, then write your own.

### claude-task-master
**Link:** https://github.com/eyaltoledano/claude-task-master | **Stars:** ~28.5k
```bash
npm install -g task-master-ai
task-master init
```
**What it is:** A task manager that breaks a project spec into steps an AI coding tool can follow.
**Use it to:** Keep a long build on track from idea to done.

### last30days-skill
**Link:** https://github.com/mvanhorn/last30days-skill | **Stars:** ~80k
```bash
git clone https://github.com/mvanhorn/last30days-skill
cp -r last30days-skill ~/.claude/skills/
```
**What it is:** Researches any topic across Reddit, X, YouTube, TikTok, Hacker News and more.
**Use it to:** Learn what people said about a topic this month, with sources.

<img src="assets/divider.svg" width="100%" alt="">


## Leads & Sales

### google-maps-scraper
**Link:** https://github.com/gosom/google-maps-scraper | **Stars:** ~8.5k
```bash
git clone https://github.com/gosom/google-maps-scraper
cd google-maps-scraper && go build
```
**What it is:** Pulls business listings from Google Maps into CSV or JSON: phones, sites, ratings, reviews.
**Use it to:** Build a local lead list by city and niche.

### OpenOutreach
**Link:** https://github.com/eracle/OpenOutreach | **Stars:** ~3.9k
```bash
git clone https://github.com/eracle/OpenOutreach
cd OpenOutreach   # then follow the install steps in its README
```
**What it is:** A self-hosted AI agent that finds fitting B2B prospects and emails them from your mailbox.
**Use it to:** Automate first-touch outreach to a clear target.

### sellbird
**Link:** https://github.com/ethanplusai/sellbird | **Stars:** ~8k
```bash
git clone https://github.com/ethanplusai/sellbird
cd sellbird   # then follow the install steps in its README
```
**What it is:** Open-source outreach tool: finds companies and decision makers, checks emails, writes and sends cold email, handles replies.
**Use it to:** Run a whole outbound campaign from one place.

### autoclip
**Link:** https://github.com/zhouxiaoka/autoclip | **Stars:** ~21k
```bash
git clone https://github.com/zhouxiaoka/autoclip
cd autoclip   # then follow the install steps in its README
```
**What it is:** A local-first tool that cuts podcasts, interviews and courses into short clips with captions and cover text.
**Use it to:** Post Shorts, Reels and TikToks from one long video.

<img src="assets/divider.svg" width="100%" alt="">


## Today's new finds

_This section is rewritten every day at 10:00 AM. Check the date below._

**Last updated:** (auto-filled daily)

- (new repo) | link | stars | 2-line install | one line on why it matters

## How the daily update works

1. Scan GitHub trending and repos gaining stars fast.
2. Scan YouTube and social for what builders are using.
3. Keep only repos that are useful for marketing, sales, content and dev work, and that look maintained.
4. Add a link, star count, 2-line install, summary and use case. Re-count stars on old entries.

## Safety

Not every repo is tested here. Read the code and the permissions a skill asks for before installing. Never paste secrets into a skill you did not read.

## Suggest a repo

Open an issue with the link and one line on why it's good.

<img src="assets/divider.svg" width="100%" alt="">

If this saved you time, **star it** and **fork it**.
