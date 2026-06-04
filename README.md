# Social Media Captions Skill

An Agent Skill that teaches Claude to write, edit, and optimize scroll-stopping, platform-correct social media captions — for Instagram, TikTok, LinkedIn, Facebook, X (Twitter), Threads, YouTube, Pinterest, Telegram, and more.

Every caption is written to earn one of three outcomes — a **stop**, a **save/share**, or a **reply** — rather than just filling a character limit.

## What it does

Drop this skill into a Claude environment and Claude will automatically reach for it whenever you ask it to write, draft, rewrite, shorten, punch up, or repurpose any social copy — a caption, hook, CTA, full post, or carousel script. It also handles meta questions like "how long should this be?", "what tone fits LinkedIn?", or "how many hashtags should I use?"

Under the hood it follows a defined protocol:

- **Goal-first writing.** It picks one objective (discovery, education, or conversion) and lets that set the length band — not the other way around.
- **Platform-aware specs.** It pulls the correct max length, preview cutoff, tone, and hashtag norms for the named platform before drafting.
- **Social SEO over hashtag stuffing.** It front-loads natural keywords the audience actually searches, reflecting how 2026 discovery works.
- **Above-the-fold hooks.** It writes the first one or two lines to land before each platform's "...more" truncation.
- **Optimized for sends and saves.** It writes copy people want to forward to one specific person — the most heavily weighted distribution signal.
- **A four-part structure.** Hook → Body → CTA → Footer, with exactly one call to action per caption.
- **A QA pass.** It runs a pre-publish checklist before delivering.

## Repository structure

```
social-media-captions/
├── SKILL.md                          # Entry point: workflow, structure, principles
└── references/
    ├── cptn-rules.md                 # Full writing protocol + pre-publish QA checklist
    ├── platform-reference.md         # Per-platform spec table (length, preview, tone, hashtags)
    └── caption-templates.md          # Reusable frameworks + one worked example per platform
```

Claude loads `SKILL.md` first, then reads only the reference file it needs for a given task — keeping quick single-caption requests fast.

## Installation

### Claude.ai (Pro / Team / Enterprise)
Upload the skill folder (or a `.zip` of it) in the Skills section of your settings. Once added, Claude will trigger it automatically when a request matches the description.

### Claude Code
Place the `social-media-captions/` folder in your skills directory so Claude Code can discover it during a session.

### Claude API
Reference the skill folder when configuring skills for your agent. Make sure `SKILL.md` and the `references/` folder ship together — the main file points to the reference files by relative path.

> Installation locations and exact steps change over time. Check the current Claude documentation for your environment if a path differs.

## Usage

Just ask. A few examples:

- "Write an Instagram caption for this product-launch photo."
- "Turn this blog intro into a LinkedIn post and an X thread starter."
- "Shorten this caption so the hook lands before the cutoff."
- "Give me three hooks for a TikTok about morning routines."
- "How many hashtags should I use on Threads?"

If you don't name a platform, Claude will ask — tone and length targets differ sharply between platforms.

## Output format

Unless you ask for something else, Claude returns:

```
Platform: <name> | Goal: <discovery|education|leads> | ~<N> characters

<the caption, formatted exactly as it should be pasted>

Above the fold: "<the text that shows before ...more>"
```

For high-stakes posts (a launch, a pinned post, an ad), it offers one or two alternate hooks. For a quick single caption, it just delivers it cleanly.

## Customizing it

The skill is designed to be edited:

- **Brand voice** — add your tone, banned words, and signature phrasings to `references/cptn-rules.md`.
- **Platforms** — update or extend the spec table in `references/platform-reference.md` as platforms change limits and ranking signals.
- **Templates** — add your own proven frameworks and worked examples to `references/caption-templates.md`.

## Limitations

- Platform character limits, preview cutoffs, and ranking signals change frequently; the spec table reflects a 2026 snapshot and should be reviewed periodically.
- The skill writes copy — it does not publish, schedule, or post to any platform.
- Best results come from giving Claude context: the platform, the goal, and a line or two about the visual or audience.

## Contributing

Issues and pull requests are welcome — especially platform spec updates, new caption frameworks, and additional worked examples. Please keep edits consistent with the four-part structure and the goal-first workflow.

## License

Released under the [MIT License](LICENSE).

---

*This skill is provided for educational and demonstration purposes. Test it in your target environment before relying on it in production.*
