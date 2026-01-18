# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Overview

This is a Claude Code skills/commands configuration for YouTube video production. Skills are in `.claude/skills/` and commands in `.claude/commands/`. User video projects go in `Ideas/`, `In Progress/`, and `Uploaded/` directories.

## Requirements

- **Playwright MCP** - Required for YouTube transcript extraction and YouTube Studio access
- **vidIQ account** - For keyword validation (free works, uses copy-paste workflow since no API)

---

## FACT INTEGRITY RULES (GLOBAL - APPLIES TO ALL SKILLS)

**These rules are NON-NEGOTIABLE. Credibility is your channel's foundation.**

### Never Infer - Only Extract
1. **From transcripts:** Only quote what was EXPLICITLY said. Never paraphrase into stronger claims.
2. **From web search:** Only use facts with direct source URLs. Never synthesize unsourced conclusions.
3. **Statistics:** Must have exact source + date. Never round, estimate, or "update" old numbers.
4. **Quotes:** Must be verbatim. Never reconstruct from memory or paraphrase as direct quotes.

### Source Attribution Required
Every factual claim in scripts, research, or presentations must have ONE of:
- `[TRANSCRIPT: Video Title, timestamp]` - From video transcript
- `[SOURCE: URL]` - From web search with verifiable link
- `[USER PROVIDED]` - User stated this directly
- `[OPINION]` - Clearly marked as opinion, not fact

### Red Flags - STOP and Verify
If you find yourself writing any of these, STOP immediately:
- "Studies show..." → Which study? Citation required.
- "Experts say..." → Which expert? Quote source required.
- "Recently..." → Exact date required.
- "Approximately..." → Get exact number or clearly mark as estimate.
- "It's known that..." → Source required.
- Numbers without attribution → Where did this come from?

### When Information is Unclear
- Say "I could not verify this claim"
- Do NOT fill gaps with plausible-sounding information
- Ask user to provide source if critical to script
- Mark unverifiable claims: `Source video claims [X], but no official source found`

### Verification Checkpoint
Before generating any script or content, present a verification checkpoint:
- List all extracted claims with their sources
- Categorize: ✅ Verified | ⚠️ Unverified | ❌ Cannot Use
- Get user approval before proceeding

---

## CRITICAL: todo.md Management

**Every video project MUST have a todo.md file.** This is the single source of truth for progress.

### When to Update todo.md

| User Says | Action |
|-----------|--------|
| "I finished [task]" | Read todo.md, mark task complete, update phase/timestamp, show next steps |
| "What's next?" | Read todo.md, show current phase and next incomplete task |
| "I want to work on [video]" | Find that video's todo.md, show current status |
| "Update my progress" | Ask what they completed, update todo.md |

### How to Update todo.md

1. Read the current `~/YT/[Video Name]/todo.md`
2. Change `- [ ]` to `- [x]` for completed items
3. Update `**Current Phase:**` to match actual progress
4. Update `**Last Updated:**` to current date/time
5. Save the file
6. Tell user what's next

---

## vidIQ Integration

Since vidIQ has no API, use this streamlined copy-paste workflow:

### When User Needs Keyword Validation

**Step 1 - Claude provides search terms:**
```
Quick vidIQ Check needed!

1. Go to: https://vidiq.com → Keywords Tool
2. Search these terms (pick best 2-3):
   - "[primary keyword]"
   - "[alternative 1]"
   - "[alternative 2]"

3. Paste back in this format:
   KEYWORD: [best one]
   SCORE: [number]
   VOLUME: [number]
   COMPETITION: [low/medium/high]
   RELATED: [comma-separated list]
```

**Step 2 - User responds with data**

**Step 3 - Claude incorporates:**
1. Uses primary keyword in title (near beginning)
2. Adds related keywords throughout script
3. Includes in description and tags

### Quick Score Interpretation

| Score | Meaning | Action |
|-------|---------|--------|
| 0-30 | Poor opportunity | Try different angle |
| 30-50 | Below average | Consider alternatives |
| 50-70 | Good opportunity | Proceed with topic |
| 70+ | Excellent | Definitely make this video |

---

## Script Writing Principles

### Adapt Structure to Content

Different topics need different structures:

| Content Type | Natural Structure |
|--------------|-------------------|
| Tutorial | Problem → Solution → Demo → Variations |
| Comparison | Context → Option A → Option B → Verdict |
| Explainer | Hook → Core concept → Examples → Implications |
| News/Reaction | The news → Why it matters → Hot take → What's next |

### Recording Type Markers
- `[FACE CAM]` - Intro, outro, transitions, personal takes
- `[SCREEN RECORDING]` - Demos, walkthroughs, code, UI

### Write for Speaking, Not Reading
- Short sentences (8-12 words)
- `[PAUSE]` for breath points
- `[EMPHASIS]` for energy shifts
- Conversational, not robotic
- No tongue-twisters

### Clip-Worthy Moments
- Write bold, quotable statements that naturally summarize insights
- Make statements self-contained (no "as I mentioned earlier")
- Aim for 3-5 genuinely strong moments per video, not forced markers

---

## Hook Formulas (First 10 Seconds)

1. **Surprising Statistic:** "[X]% of people [do thing wrong]..."
2. **Contrarian Hot Take:** "Everyone tells you to [X]. That's wrong..."
3. **Future Pacing:** "By the end of this, you'll be able to..."
4. **Problem Agitation:** "If you're struggling with [X]..."
5. **Curiosity Gap:** "There's a reason [experts] do this..."

