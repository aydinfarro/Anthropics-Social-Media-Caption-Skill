---
name: social-media-captions
description: >
  Write, edit, and optimize high-performing social media captions for any
  platform — Instagram, TikTok, LinkedIn, Facebook, X (Twitter), Telegram,
  Threads, YouTube, Pinterest, and more. Use this skill whenever the user asks
  to write, draft, rewrite, shorten, punch up, or repurpose a caption, post,
  hook, or CTA for social media, or asks how long a caption should be, what tone
  fits a platform, or how many hashtags to use — even if they don't say the word
  "caption." Also use it to adapt one piece of content into platform-specific
  versions.
edition: "2026"
---

# Social Media Caption Writing

A protocol for producing scroll-stopping, platform-correct captions. The goal of
every caption is to earn one of three things: a **stop** (someone reads instead
of scrolling), a **save/share** (the most heavily weighted distribution signal in
2026), or a **reply**. Write to those outcomes, not to the character limit.

## When to use this skill

Trigger this for any request to write or improve social copy: a single caption,
a hook, a CTA, a full post, a carousel script, or one idea repurposed across
several platforms. If the platform isn't stated, ask — tone and length targets
differ sharply by platform (see `references/platform-reference.md`).

## Workflow

Follow these steps in order. Don't skip step 1 — the goal sets the length.

1. **Define the goal.** Pick one objective. It determines the length band:
   - **Discovery / awareness** → short, ~30–90 characters of hook.
   - **Education / authority** → medium, ~100–220 characters of value.
   - **Leads / conversion** → longer, ~300–900 characters with proof and a CTA.
2. **Confirm the platform** and pull its spec (max length, visible preview,
   length goal, tone, hashtag norm) from `references/platform-reference.md`.
3. **Research the search terms** the audience actually types, and weave them into
   the first two lines. In 2026, natural keywords (social SEO) drive discovery
   more than hashtags do.
4. **Pick a framework** from `references/caption-templates.md`:
   - `Hook → Context → CTA` — best for discovery.
   - `Problem → Promise → Proof` — best for credibility and education.
5. **Draft using the four-part structure** below.
6. **Run the QA checklist** in `references/cptn-rules.md` before delivering.
7. **Deliver** the caption plus, when relevant, the character count and which
   words sit "above the fold" (before the platform's "...more" cutoff).

## The four-part caption structure

Every caption is built from these parts. The footer is optional on short posts.

1. **Hook (lines 1–2).** A provocative question, bold claim, or surprising
   number that stops the scroll. State the payoff — a mistake avoided or a result
   achieved. This must clear the platform's preview cutoff (e.g. ~125 chars on
   Instagram, ~140 on LinkedIn mobile) so it lands before "...more."
2. **Body / context.** Deliver on the hook. Break it into short lines, bullets,
   or a numbered list — never a wall of text.
3. **Call to action (CTA).** Exactly one ask. Two asks cause decision fatigue and
   both get ignored. Examples: "Save this," "Tag someone who needs it,"
   "Comment [keyword] and I'll send it."
4. **Footer.** Keywords and a small set of hashtags, pushed to the bottom and set
   off with white space.

## Core principles (condensed)

- **Above the fold wins.** Front-load the value; most platforms truncate the
  caption after the first ~125–477 characters depending on platform.
- **Social SEO over hashtags.** Keywords in the first lines beat hashtag stuffing.
- **Optimize for sends.** DM shares and saves are weighted most heavily in 2026 —
  write things people want to send to one specific person.
- **3-second match.** The hook must match the first 3 seconds of the visual.
- **Human, not "perfect."** Specific, slightly imperfect, brand-voiced copy beats
  polished AI-sounding text. Add a real detail or opinion.

## Reference files

Read the relevant file when you need detail; don't load all three for a quick
single-caption request.

- **`references/cptn-rules.md`** — the full writing protocol: principles,
  structure, writing process, and the pre-publish QA checklist. Start here for
  the "how."
- **`references/platform-reference.md`** — the normalized spec table for every
  platform (max length, visible preview, length goal, tone, hashtag norm, link
  behavior, emoji counting). Read this whenever a platform is named.
- **`references/caption-templates.md`** — reusable frameworks plus one worked,
  on-spec example per major platform (the golden paths). Read this when drafting.

## Output format

Unless the user asks otherwise, return:

```
Platform: <name> | Goal: <discovery|education|leads> | ~<N> characters

<the caption, formatted exactly as it should be pasted>

Above the fold: "<the text that shows before ...more>"
```

Offer one or two alternate hooks when the request is high-stakes (a launch, a
pinned post, an ad). For a single quick caption, just deliver it cleanly.
