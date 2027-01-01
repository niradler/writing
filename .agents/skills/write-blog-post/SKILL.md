---
name: write-blog-post
description: Draft, structure, and prepare technical articles for Piece by Piece (blog.niradler.com) with sourced evidence, plain engineering voice, diagrams, GEO/SEO readiness, and automated checks. Use when drafting a new blog post, turning notes, logs, benchmarks, or a repository into an article, or substantially reworking a post in site/posts/.
---

# Write a Blog Post for Piece by Piece

Write engineering articles that earn a peer's time: lead with the concrete finding or problem, prove every claim with an artifact, include an honest limitations section, and strip machine-generated fluff before publishing.

## Mode: Transcribe vs Co-author

Decide the mode before writing.

- **Transcribe**: source artifacts exist (code, logs, benchmark runs, PRs, transcripts, primary sources). Write only what the source supports. Never invent numbers, flags, benchmark scores, defaults, or biographical details. Mark missing facts `[confirm: X]` and list them as open items.
- **Co-author**: drafting from a rough idea or outline with the author. Propose structure and angles, mark unconfirmed proposals clearly (`[confirm: ...]`), and confirm concrete facts before turning them into published claims.

## Core Standards

1. **One thesis, one reader.** State the single takeaway in one sentence before drafting. Write for a working software, infra, or AI engineer who skims, checks numbers, and detects hand-waving immediately.
2. **Concrete before abstract.** Open with the result, command, failure, or real case, then explain the mechanism. Never open with history or throat-clearing ("In today's fast-paced world...").
3. **Every claim carries an artifact.** Back claims with a measured number and its unit, a command, a version string, a file path, a log output, a runnable snippet, or a link to a primary source. Keep sample sizes, baselines, and measurement conditions visible. Include only numbers the reader can use (see "Every number must be worth something to the reader").
4. **One honest section is mandatory.** Name what failed, what was reverted, what the experiment cannot prove, or where the approach breaks (e.g., "What is still hard", "Scoring traps I hit", "What this experiment can't tell you", "Caveats").
5. **Write for humans and answer engines.** This blog publishes `llms.txt` and `llms-full.txt`. Make headings carry information ("On fresh bugs, Codex passed 35 of 40 tests" beats "Results"). Ensure key facts survive when an agent reads raw Markdown without visual layout.
6. **Check consistency across the archive.** Search `site/posts/` for prior posts on the same topic so numbers do not contradict earlier articles and related posts cross-link cleanly.

## Voice and Prose Rules

- **Research links and privacy**: Link readers to the public benchmark repository using ordinary Markdown links. Keep supporting notes, raw receipts, and workstation setup exports out of the site's public media. Include only hardware and test conditions that change how readers interpret a result.

- **Register**: plain, direct senior-engineer voice. First person `I` for hands-on experiments and opinions, `we` for team work. Take a clear position where evidence supports it; state uncertainty plainly where evidence is thin.
- **Every number must be worth something to the reader**: before keeping a number, ask what the reader learns or decides from it. If the answer is nothing, drop it, even when it is true and measured. Keep results from tests, benchmarks, and real runs that support the point: pass rates, scores, cost, time, limits, sample sizes, and the graphs that show them. Drop lines of code, file and step counts, exit codes, internal defaults, false precision ("9 min 18 s" when "about nine minutes" says it), and table rows where every value is the same. Say it in words instead: "small", "every attacker", "a few seconds". State a number once. Titles, headings, descriptions, and cover text are the strictest place: leave numbers out unless the number is the finding itself ("Codex passed 35 of 40 tests"). "What three runs showed" and "Two choices in one profile" only count things, so write the point instead.
- **Nir's request is a brief**: rewrite it. Never reuse its wording or structure in the title, slug, description, headings, or PR text.
- **Punctuation**: zero em dashes (`—` or `--`) in prose and titles. Zero semicolons (`;`) in prose. Use periods, commas, colons, or parentheses instead. Use straight ASCII quotes (`"` `'`).
- **Paragraphs and rhythm**: one idea per paragraph, usually 1-4 sentences. Mix short sentences (<10 words) with longer ones. Each paragraph must depend on the previous one.
- **Headings**: sentence case for `##` and `###` headings. No emojis in headings.
- **Lists**: use lists for genuinely enumerable steps, comparisons, or caveats. Avoid walls of bold-led bullets (`- **Label.** ...`); write prose or plain `Label: explanation` items instead.
- **No AI slop**: avoid banned vocabulary (`delve`, `seamless`, `game-changer`, `utilize`, `pivotal`, `in order to`, `serves as`), contrast-pivot aphorisms ("It's not X, it's Y"), infomercial hooks ("The catch?"), hollow intensifiers (`genuinely`, `truly`), and generic closers ("The future looks bright").

## Post Archetypes

Choose the shape that fits the material before outlining. Load [references/post-archetypes.md](references/post-archetypes.md) for section skeletons and frontmatter templates.

- **Experiment / Benchmark Report**: reproducible runs, explicit baseline, per-case breakdown, scoring traps, limits, methodology.
- **Field Guide / Comparison**: multi-source synthesis, evidence strength markers, comparison tables, decision rules, caveats, full source list.
- **How We Built X / Architecture**: concrete loop or system diagram, one real walkthrough end to end, human-in-the-loop boundaries, lessons with receipts, what is still hard.
- **Build Log / Tool Walkthrough**: concrete problem, minimal working setup, runnable code/commands, tradeoffs, next concrete step.

## Visuals, Cover Image, and Diagrams

Every published post **must** have a local raster cover image (`cover` + `coverAlt` in frontmatter, stored at `site/public/media/<slug>/cover.jpg` or `cover.png`). Both `npm run check` and `npm run check:slop` treat a missing cover as a hard blocker; **never open or merge a post PR without a cover image**.

- **Cover image**: use a 16:9 raster PNG/JPG (`1280x720` or wider) built with the cover workflow in `blog-diagrams`: state the post's claim in one sentence, test distinct visual jobs (explanatory diagram, literal scene, or metaphor — avoiding generic dark sci-fi/orb filler), and judge at feed thumbnail size before polishing. For architecture and systems posts, clean light-canvas explanatory diagrams (such as `site/public/media/your-database-already-has-an-authorization-system-you-re-just-not-using-it/cover.png` and `site/public/media/harness-engineering/cover.jpg`) or a hero data chart generally outperform decorative art. Inspect every label and icon before committing.
- **Inline diagrams**: if the post explains a feedback loop, multi-component architecture, protocol, or quantitative comparison, add a purpose-built diagram or data chart instead of describing topology in prose. Use the `blog-diagrams` skill for SVG design tokens, dark-card layout, accessibility, and motion rules.
- Store all post media under `site/public/media/<slug>/`.
- Reference media with root-relative paths (`/media/<slug>/file.svg`, `.png`, or `.jpg`).
- Never leave remote image URLs in Markdown.
- Every image and `cover` must have specific, descriptive alt text (never empty, never a copy of the post title).

## Frontmatter and Repo Conventions

Create the post at `site/posts/<slug>.md`. Pick a short, descriptive, lowercase hyphenated slug that is not in `RESERVED_PATHS` (`lib/site.mjs`).

```yaml
---
title: "Specific title naming the topic and payoff"
description: "140-260 char summary of the problem and the finding, with a key result if there is one, for cards, OG tags, and llms.txt."
publishedAt: "YYYY-MM-DDT12:00:00.000Z"
updatedAt: "YYYY-MM-DDT12:00:00.000Z"
tags:
  - primary-topic
  - secondary-topic
sourceUrl: "https://blog.niradler.com/<slug>"
originalUrl: "https://blog.niradler.com/<slug>"
cover: /media/<slug>/cover.png
coverAlt: "Concrete description of what the cover image shows"
---
```

Notes:

- Keep `sourceUrl` and `originalUrl` equal to `https://blog.niradler.com/<slug>` (enforced by `scripts/check-content.mjs`).
- Follow frontmatter with `# <Title>` matching `title`.
- Do not invent dates, tags, or alt text. Use `draft: true` only if the post must stay excluded from RSS, sitemap, and `llms.txt`.

## Drafting Workflow

1. **Gather sources.** Read the logs, code, notes, or URLs first. Check `site/posts/` for related posts.
2. **Pick archetype and outline.** Confirm the thesis, section headings, planned diagrams/charts, and any `[confirm: ...]` gaps.
3. **Draft body, then title and description.** Write the title and `description` last so they reflect the actual evidence.
4. **Create visuals.** Build any SVGs (via `blog-diagrams`) or charts and save them under `site/public/media/<slug>/`.
5. **Run automated checks:**
   ```bash
   npm run check:slop -- site/posts/<slug>.md
   npm run check:svg -- site/public/media/<slug>/*.svg
   ```
   Fix every `P0` and `P1` issue, and review `P2` flags for rhythm and density.
6. **Run a fresh-context review.** Use the `review-blog-post` skill in `detect` mode in a separate session or subagent so the reviewer evaluates evidence, contradictions, and voice without author bias.
7. **Verify site build and checks:**
   ```bash
   npm run check
   npm run build && npm run check:built
   npm run build:production && SITE_TARGET=production npm run check:built
   npm run format:check
   ```

## Done When (Pre-Merge Gate)

- **Cover image present and verified**: `cover` points to an existing local raster file under `site/public/media/<slug>/` with descriptive `coverAlt`. **Never merge a post PR without a cover image.**
- Every number, quote, and technical detail traces to a verified source (zero `[confirm: ...]` markers left).
- `npm run check:slop -- site/posts/<slug>.md` reports zero `P0` and `P1` issues.
- `npm run check:svg -- site/public/media/<slug>/*.svg` reports zero `P0` and `P1` issues (if the post has SVGs).
- Fresh-context `review-blog-post` pass has been addressed.
- Every media asset is local under `site/public/media/<slug>/` with descriptive alt text.
- `npm run check`, both builds + `check:built`, and `npm run format:check` pass.
