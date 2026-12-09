# NOTICE

Brand OS · Copyright (c) 2026 Daniel Cardoso · MIT License (see [`LICENSE`](LICENSE)).

## How Brand OS relates to other projects

**English.** Brand OS is original text. It was written with other open skills as a base: we read them, compared them with our drafts and rewrote the method in our own words. No file from those projects is included in this repository. In their own territory they do more than Brand OS does (scripts, detectors, reference libraries, deeper catalogs), and we recommend using them directly, each for what it does best, depending on your workflow.

**Português.** O Brand OS é texto original. Foi escrito tendo outras skills abertas como base: lemos, comparamos com os nossos rascunhos e reescrevemos o método com as nossas palavras. Nenhum arquivo desses projetos está incluído neste repositório. No território delas, elas fazem mais do que o Brand OS (scripts, detectores, bibliotecas de referência, catálogos mais fundos), e recomendamos usá-las diretamente, cada uma no que faz melhor, conforme o seu fluxo de trabalho.

## Bases

Projects that shaped whole parts of the system.

| Project | License | Where it informed Brand OS |
|---|---|---|
| [design-skills](https://github.com/zstvns/design-skills) · Zach Stevens | MIT | The how-much-to-change verdict (`brand-compass`, `brand-audit`); emotional target and fixed core × flexible range (`brand-strategy`); abstraction of references, logo checks and art direction (`visual-identity`); one page per foundation, corrections that become rules and motion character (`design-system-builder`); one job per section (`digital-presence`); the principle that ban lists age and tests don't (whole system) |
| [Impeccable](https://github.com/pbakaus/impeccable) · Paul Bakaus | Apache-2.0 | Screen modes, finish floor and hardening (`screen-composer`); scored heuristics, cognitive load, test personas, severity and named moves (`design-critic`); “refining preserves, redesigning replaces” (`brand-compass`); its platform references were used to cross-check `hig-consultant` and to assemble `material-consultant` |
| [marketingskills](https://github.com/coreyhaines31/marketingskills) · Corey Haines | MIT | Tests for copy, editing passes, ad angles and one job per email (`copy-composer`); the difference between banning a pattern and capping it (`no-slop`); part of the English signals in `no-slop/references/language-en.md` |
| [Humanizer](https://github.com/blader/humanizer) · Siqi Chen | MIT | Families of patterns, fact checking and when not to act (`no-slop`); part of the English signals in `no-slop/references/language-en.md` |
| [web-design-guidelines](https://github.com/vercel-labs/agent-skills) · Vercel | MIT | The rule set behind `web-consultant`, rewritten and sorted into three drawers. The living source is Vercel's Web Interface Guidelines |
| [apple-hig-designer](https://github.com/axiaoge2/apple-hig-designer) · Apple HIG Designer Contributors | MIT | Starting point for `hig-consultant`, reorganized as a consultant that gives opinions instead of generating Apple-style components |
| [brand-skills](https://github.com/cofoundy/brand-skills) · Cofoundy SAC | MIT | Conflict search before the shortlist, validating an existing name, sound tests and the Portuguese notes (`naming`) |
| [ai-marketing-skills](https://github.com/BrianRWagner/ai-marketing-skills) · Brian Wagner | MIT | Positioning audit (`brand-strategy`); extracting a voice from existing texts (`verbal-identity`); presence in AI answers (`digital-presence`); the quick, standard and deep depths (whole system) |

## Specific ideas

Projects from which one idea or one format came.

| Project | License | What came from it |
|---|---|---|
| [ui-design](https://github.com/mblode/agent-skills) · Matthew Blode | MIT | The clean-up ladder for an interface: delete, reduce, reconcile, restyle (`no-slop`) |
| [no-slop-design](https://github.com/agshinrajabov/no-slop-design) · Agshin Rajabov and contributors | MIT | A genre is not the problem, its untouched default is (`no-slop`) |
| [ux-writing](https://github.com/humbleteam/ux-writing) · Humbleteam | MIT | A missing fact becomes a visible slot, never a guess (`verbal-identity`, `copy-composer`, `no-slop`) |
| [copychief](https://github.com/robpalmer99/claude-code-copywriting-skills) · Rob Palmer | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) | The line-by-line review format (`copy-composer`). Adapted: rewritten and shortened |
| [logo-design-skill](https://github.com/kaankiziltug/logo-design-skill) · kaankiziltug | MIT | Types of mark and logo tests (`visual-identity`) |
| [designer-skills](https://github.com/Owl-Listener/designer-skills) · MC Dean | MIT | Directions that differ in what the user does (`screen-composer`); voice by interface state (`verbal-identity`); brand consistency in critique (`design-critic`) |
| [skills](https://github.com/ibelick/skills) · Julien Thibeaut | MIT | Order of evidence when reading an existing interface (`project-scan`); the single-file system summary (`design-system-builder`) |
| [Brand-building-skills](https://github.com/arnabbagxd/Brand-building-skills) | MIT | Brand signals to follow after launch (`launch-plan`) and brand architecture models (`brand-strategy`) |
| [stitch-skills](https://github.com/google-labs-code/stitch-skills) · Google | Apache-2.0 | The single-file system summary (`design-system-builder`); the three dials of a screen (`screen-composer`) |
| [ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) · Next Level Builder | MIT | The three dials of a screen (`screen-composer`) |
| [skills](https://github.com/anthropics/skills) · Anthropic | Apache-2.0 | The shape of a brand skill, used by `brand-guardian` |

Two of the projects above credit their own sources for parts we drew on: Impeccable's platform references (iOS and Android) credit [platform-design-skills](https://github.com/ehmo/platform-design-skills) (MIT), and the naming skill in brand-skills credits [naming](https://github.com/glacierphonk/naming) (MIT).

## Platform guidelines and methods

- `hig-consultant`, `material-consultant` and `web-consultant` describe public guidelines from Apple, Google and Vercel in our own words. They are not affiliated with or endorsed by those companies, and each one tells the reader to confirm in the current documentation.
- `writing-lens` describes how a few brands write, by mechanism, from their public style guides. It reproduces no text from them and is not affiliated with them.
- `design-critic` uses Jakob Nielsen's ten usability heuristics, and `feature-shaper` uses the Kano model. Both are named where they are used.

## Trademarks

Apple, Google, Material Design, Vercel and the brand names mentioned in `writing-lens` belong to their owners and are used only to identify the guidelines and styles being discussed.
