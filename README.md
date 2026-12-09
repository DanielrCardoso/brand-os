# Brand OS

**English** · [Português](README.pt-BR.md)

A system of 26 skills for AI agents that takes a brand, or an app, from zero to launch. Every skill ends by naming the next step and the next skill, so the work doesn't turn into a pile of loose parts, and all of them share one method for escaping the average answer.

> **Status: first version (0.1.0).** The skills have been written and reviewed, but not yet tested on real projects or compared blind against the same request without the skill. Treat this as a working draft and report what fails.

## How it works

- **Source Document.** One file per project, with 18 sections, holds what has been decided. Each skill reads the sections it needs and hands back a block ready to paste. The conversation is not the source: the next one starts blank.
- **Always a next step.** Every answer closes with one concrete action and the skill that comes next.
- **Three depths.** Quick, standard and deep. Say which one you want in the request.
- **Tests, not lists.** Lists of clichés age. The system uses tests that don't: name swap (would a competitor sign this?), no logo (can you still tell whose it is?), only here (would the idea fit any other product?).
- **Nothing made up.** What is missing becomes a `GAP`, never an invented number, testimonial or measurement.
- **Premise is not style.** From a reference you take the reason behind a decision, never the look.

## The skills

### Process (18)

| Phase | Skills | You move on when |
|---|---|---|
| 0 · Base | `brand-compass`, `project-scan` | The Source Document exists |
| 1 · Discovery | `market-scan`, `user-research`, `brand-strategy` | The positioning wouldn't fit a competitor |
| 2 · Identity | `naming`, `verbal-identity`, `visual-identity` | The name is checked and a visual direction is chosen |
| 3 · Product | `product-architecture`, `feature-shaper`, `design-system-builder`, `screen-composer`, `design-critic` | Screens have every state, critiqued and tested |
| 4 · Presence | `digital-presence`, `content-system` | The storefronts are ready and the cadence is sustainable |
| 5 · Launch | `launch-plan`, `brand-audit` | Activation is measurable and no critical deviation is open |
| Any phase | `reference-lens` | |

### Support (8)

| Skill | What it is for |
|---|---|
| `project-interview` | An interview, one question at a time, that tells you where the project stands and what to do now |
| `hig-consultant` | The eye of Apple's guidelines, without copying Apple's look |
| `material-consultant` | The eye of Material Design 3, for Android |
| `web-consultant` | Review of web interface code against Vercel's guidelines |
| `writing-lens` | Seven writing profiles by mechanism, without imitating anyone's voice |
| `brand-guardian` | Packs your brand into a skill of its own |
| `copy-composer` | Writes and edits pages, ads, emails and headlines |
| `no-slop` | Takes the generic out of a text or an interface |

## Where to start

- **From zero:** ask `brand-compass` to start a project.
- **A project already in development:** run `project-scan` inside the repository and take the x-ray to `brand-compass`.
- **Not sure where you stand:** ask `project-interview` for an interview and say how much time you have.
- **Just one question:** `design-critic` for a screen, `feature-shaper` for a feature idea, `no-slop` for a text.

## Languages

The repository has two trees with the same skills: [`en/`](en) and [`pt-BR/`](pt-BR). The Portuguese tree is the source; the English one is a translation. If they diverge, Portuguese wins.

There are four "languages" in play, and only two of them change the content:

| Layer | Does it change the content? |
|---|---|
| Language of the instructions (the tree you install) | No. It changes who can read and review them. |
| Language of the conversation | No. A skill answers in the language of whoever is asking. |
| The brand's working language (the language its pieces are published in) | Yes: signals of generic text, writing conventions, the phonetics of names. |
| Market (the country the brand operates in) | Yes: trademark registration, channels, formats. |

What depends on the working language lives in reference files inside the skill (`references/language-pt-BR.md`, `references/language-en.md`), and what depends on the country lives in `references/market-BR.md`. Today there are packs for Brazilian Portuguese and English, and for the Brazilian market, in `no-slop`, `copy-composer`, `verbal-identity` and `naming`. `brand-compass` asks for the working language and the country once and records them in section 1 of the Source Document.

## Install

Install one tree, not both.

**Claude Code**

Run in the terminal:

```bash
claude plugin marketplace add DanielrCardoso/brand-os && claude plugin install brand-os@brand-os
```

For the instructions in Portuguese, swap the last part for `brand-os-pt-br@brand-os`. Restart Claude Code afterwards.

**Codex**

Run in the terminal:

```bash
d=$(mktemp -d) && curl -fsSL https://github.com/DanielrCardoso/brand-os/archive/refs/tags/v0.1.0.tar.gz | tar -xz -C "$d" && mkdir -p ~/.agents/skills && cp -R "$d/brand-os-0.1.0/en/skills/." ~/.agents/skills/
```

For the instructions in Portuguese, swap `en/skills` for `pt-BR/skills`. Restart Codex afterwards.

**Claude app (web or desktop)**

Zip each skill's folder and upload it in the skills settings. Skills that have a `references/` folder need it in the zip.

## What these skills don't do

- **They ship no tools.** There are no scripts for auditing a logo, measuring a site or detecting problems automatically. For those, see the recommendations below.
- **They don't guarantee platform numbers.** The ones in the consultants (Apple, Android, app stores) were checked from memory and they change: each consultant tells you to confirm in the current documentation.
- **They don't replace real people.** `user-research` plans and synthesizes; you do the interviewing.
- **They don't give legal advice.** Trademark registration, terms and privacy need a professional.
- **The list of generic-text signals in Portuguese** is our adaptation of English-language sources and has not been validated on real texts yet.

## Security

- **Text only.** The repository holds only text: Markdown files, three JSON manifests and the license. There are no scripts, executables or install hooks.
- **What the skills ask the agent to do.** Some read files of your project (`project-scan`, `web-consultant`) or use web search when it is available (`market-scan`, `naming`). The ones that read code don't change it: `project-scan` is read-only and forbids copying keys, passwords and personal data, and `web-consultant` only fixes something if you ask.
- **Install a tagged version.** A skill is a set of instructions the agent follows, from here or from anywhere else: read what you install and prefer a published version to the main branch. The Codex command above already installs the published version, v0.1.0.
- **Found a problem?** Open an issue in the repository.

## Bases and recommendations

Brand OS was built with other open skills as a base: we read them, compared them and rewrote the method in our own words. We recommend using those skills directly, each for what it does best, depending on your workflow:

| If your workflow calls for | Use |
|---|---|
| Refining an interface day to day, with an automatic detector and screenshots | [Impeccable](https://github.com/pbakaus/impeccable) |
| Executing identity, logo, system and site with a coding agent | [design-skills](https://github.com/zstvns/design-skills) |
| Marketing beyond the brand: conversion, search, ads, pricing | [marketingskills](https://github.com/coreyhaines31/marketingskills) |
| Cleaning up English text with a tested catalog of patterns | [Humanizer](https://github.com/blader/humanizer) |
| Auditing and cleaning an implemented interface, file by file | [ui-design](https://github.com/mblode/agent-skills) |
| Producing a logo with SVG auditing and variant export | [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) |
| Names with availability checks | [brand-skills](https://github.com/cofoundy/brand-skills) |
| Reviewing web interface code | [web-design-guidelines](https://github.com/vercel-labs/agent-skills) |
| Interface text: buttons, errors, empty states | [ux-writing](https://github.com/humbleteam/ux-writing) |
| Building Apple-style interfaces in code | [apple-hig-designer](https://github.com/axiaoge2/apple-hig-designer) |

The full list of bases, with licenses and what came from each, is in [`NOTICE.md`](NOTICE.md).

## License

[MIT](LICENSE). The bases keep their own licenses.
