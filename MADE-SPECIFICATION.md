# MADE: Measure of AI in Design & Execution, Specification v1.0.0-rc6

- **Version:** 1.0.0-rc6
- **Status:** Release Candidate
- **Canonical URI:** https://madespec.org/
- **Repository:** https://github.com/MobyGamer/MADE-specification
- **Specification License:** [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)
- **Date:** December 2026
- **Author:** Jim Leonard (<mobygamer@gmail.com>)
- **Templates, Badges, Tags, & Code License:** [CC0 1.0 Universal (Public Domain)](https://creativecommons.org/publicdomain/zero/1.0/)

---

## 1. Purpose & Philosophy <!-- nav: Purpose & Philosophy -->

**MADE (Measure of AI in Design & Execution)** is a voluntary, author-declared rating framework for published creative and technical works, including software, games, written publications, visual art, and recorded music. It gives creators a clear way to communicate whether and how AI was used in their projects. What sets MADE apart from previous AI disclosure scales is that it rates *conceptual design* separately from *tangible production*, rather than reducing an entire project to a single number.

### Why Single-Number Scales Fail
Different audiences, creative disciplines, and platforms care about different aspects of how a work was made. Some care primarily about *conceptual origin* (whether the underlying ideas, architecture, plot, or composition came from a human mind), while others care primarily about *tangible craft* (whether the code, prose, artwork, or recording was produced by hand).

Most disclosure scales and frameworks[^1] collapse both categories onto a single numeric spectrum or a single category label, routinely placing *brainstorming and ideation* at a lower number than *tangible production*. Merging these two independent categories into one score obscures how a work was actually made:
1. A creator who prompts an AI model for all creative concepts, *and then manually types, codes, or illustrates the result*, receives a "low" AI rating, obscuring that the underlying design originated from AI.
2. A creator who conceives a 100% original design, hand-crafts the primary work, and uses AI strictly to handle repetitive procedural tasks (such as writing file-conversion utilities, or cleaning up audio and image noise) is assigned a "high" AI rating, obscuring that the core design and primary craft are human-authored.

### MADE's Balanced Alternative: Separating Ideation from Execution
MADE resolves this problem by evaluating a project across two distinct rating categories, each scored from `0` to `4`:
- **Ideation (`I0` to `I4`)** measures how the ideas, concepts, structure, design, composition, or algorithms were originated.
- **Execution (`E0` to `E4`)** measures how the tangible work (code, prose, visual art, music, etc.) was produced.

Both categories use the same five symmetrical, whole-number levels:
- **`0`: Unassisted**
- **`1`: Assisted**
- **`2`: Hybrid**
- **`3`: Directed**
- **`4`: Autonomous**

**MADE is a descriptive measurement standard, not a value judgment.** It separates conceptual origin from tangible production so creators can describe their process accurately, leaving audiences to apply their own priorities.

In many creative disciplines, ideation and execution happen iteratively and continuously inform one another, rather than unfolding in two strictly isolated phases. MADE separates them as a practical disclosure shorthand for published artifacts (comparable to film or album credits distinguishing composition from performance and production), not as a claim that the two are philosophically or aesthetically separable. Ephemeral live performances, as well as projects where a creator simply prefers a brief plain-English note, remain outside MADE's intended scope.

### Example Usage

Assume a creative project was 100% designed by a human, who then used AI to generate the supporting material alongside hand-crafted primary work. The project's author could then self-disclose the following MADE score:

```markdown
MADE: I0 / E2

# Expanded form
MADE: I0 / E2 (Ideation: Unassisted; Execution: Hybrid)

# Shorthand form, disclosing what tools were used
MADE: I0 / E2 [Claude Code, Midjourney]
```

---

## 2. Ideation Levels (`I0` to `I4`) <!-- nav: Ideation -->

The **Ideation** level measures the intellectual and creative origin of the work, including its core concepts, narrative themes, visual design, musical composition, or software algorithms.

| Level | Title | Definition | Examples Across Creative & Technical Fields |
| :--- | :--- | :--- | :--- |
| **`I0`** | **Unassisted** | 100% human-originated concepts, designs, compositions, and algorithms. Zero AI consultation. | **Programming:** Designing an algorithm or system architecture solely from personal knowledge and non-AI documentation.<br>**Writing:** Conceiving a novel's plot, characters, and chapter structure independently.<br>**Art:** Designing characters, layouts, and color palettes entirely from imagination and traditional references.<br>**Music:** Composing melodies, harmonies, and arrangements without querying any AI tool. |
| **`I1`** | **Assisted** | Core concepts and designs are human-originated. AI used only for background research or minor conceptual refinements. | **Programming:** Inventing an original algorithm while using an LLM to review mathematical formulas and test minor edge-case tweaks.<br>**Writing:** Plotting an original historical novel while using AI to summarize archival documents or verify period timelines.<br>**Art:** Designing an original illustration while using AI to search for historical costume references.<br>**Music:** Composing an original song while querying an AI tool for candidate lyric rhymes, thematic phrasing, or instrumentation references. |
| **`I2`** | **Hybrid** | A human set the creative vision and used AI interactively to generate, iterate on, or refine specific elements or sections. | **Programming:** Designing an application architecture by iteratively prompting an LLM to generate and compare candidate subsystem designs.<br>**Writing:** Developing worldbuilding lore or secondary subplot beats through iterative prompting and human selection.<br>**Art:** Iterating on rough composition thumbnails and visual motifs using an AI tool before illustrating.<br>**Music:** Composing a main theme by hand and using an AI tool to generate candidate chord progressions or counter-melodies. |
| **`I3`** | **Directed** | A human provided a high-level goal; AI generated the primary structure or design choices, curated by the human. | **Programming:** Prompting an AI with desired input/output goals and using the AI-generated data structures and architecture after human review.<br>**Writing:** Prompting an AI to generate several chapter outlines from a one-paragraph premise and curating the best outline.<br>**Art:** Generating multiple concept layouts from a text prompt and selecting one as the blueprint for production.<br>**Music:** Prompting an AI for song structures and harmonic progressions in a specific genre and curating the arrangement. |
| **`I4`** | **Autonomous** | AI generated the project concept, design, and creative direction from a minimal prompt with little or no human conceptual input. | **All Fields:** Prompting an AI system to generate a software project concept, story premise, visual theme, or musical composition from a minimal, open-ended request. |

---

## 3. Execution Levels (`E0` to `E4`) <!-- nav: Execution -->

The **Execution** level measures how the finished work (source code, prose, visual artwork, or audio recordings) was produced and reviewed.

| Level | Title | Definition | Examples Across Creative & Technical Fields |
| :--- | :--- | :--- | :--- |
| **`E0`** | **Unassisted** | 100% human-produced code, prose, illustration, or musical performance by the human creator. | **Programming:** Writing source code or assembly routines completely by hand.<br>**Writing:** Typing and editing a manuscript manually without generative text tools.<br>**Art:** Drawing, painting, or modeling artwork entirely by hand.<br>**Music:** Performing, sequencing, mixing, and mastering audio manually using only traditional (non-AI) tools, or read-only meters that do not modify the output signal. |
| **`E1`** | **Assisted** | 100% human-authored primary output. AI is used strictly for diagnostics, proofreading, syntax checking, or minor cleanup. | **Programming:** Writing code manually and using an LLM to scan for off-by-one bugs or syntax errors.<br>**Writing:** Writing prose by hand while using AI as an interactive phrase thesaurus or proofreader.<br>**Art:** Hand-painting digital art, then using AI tools strictly for automated dust removal or minor margin bleed extension for print preparation.<br>**Music:** Recording live instruments and using AI-assisted plugins strictly for corrective signal cleanup (such as spectral denoising, dynamic EQ, pitch correction, or restoring a clipped sample) without generating new musical material. |
| **`E2`** | **Hybrid** | Combined human and AI production, where human-crafted work is blended or paired with AI-generated sections or assets. | **Programming:** Hand-coding the core application engine while using AI to generate test harnesses, build scripts, or CLI parsers.<br>**Writing:** Writing the primary text of a book or article while using AI to generate summary tables, indexes, or data charts.<br>**Art:** Hand-drawing all characters and foregrounds while using AI to assist with repetitive background textures or in-between animation frames.<br>**Music:** Performing lead vocals and primary instruments by hand while using AI to generate secondary accompaniment stems or drum fills. |
| **`E3`** | **Directed** | AI produced the output strictly from detailed human specifications and constraints, verified by the creator. | **Programming:** Providing an LLM with a detailed, human-authored specification and algorithm so it writes a companion utility in a secondary language, followed by human testing.<br>**Writing:** Translating a human-authored book into another language using AI under strict glossary constraints, followed by human review.<br>**Art:** Generating rendered assets using a workflow tightly constrained by human-drawn control maps, depth maps, and manual paint-overs.<br>**Music:** Synthesizing a vocal or orchestral performance from a human-written score and lyric sheet, followed by manual mixing. |
| **`E4`** | **Autonomous** | Generated end-to-end by AI from minimal prompts with little or no human specification or review. | **All Fields:** Accepting bulk AI-generated code without reviewing the logic ("vibe-coding"), or publishing raw AI-generated text, images, or music directly from a prompt. |

---

## 4. Disclosure Format & Syntax <!-- nav: Format & Syntax -->

At its simplest, a MADE disclosure always begins with the `MADE:` prefix (including the colon), followed by a single Ideation level (`I0` to `I4`) and a single Execution level (`E0` to `E4`) separated by a forward slash (`/`). For example:

`MADE: I1 / E0`

For most works, or whenever an author prefers a single project-wide summary (such as `MADE: I1 / E0` or `MADE: I0 / E2`), this single rating is all that is necessary. When first introducing MADE in prose alongside a rating, authors are encouraged to spell out its full name (**MADE (Measure of AI in Design & Execution)**) or [link to the specification](https://madespec.org/).

MADE also defines an optional **layered disclosure format** for creators who want finer granularity across multi-component projects. Instead of folding an entire release into one summary level, authors can list the specific levels used across distinct parts in the overall score (for example, distinguishing an `I0 / E0` core engine from `I1 / E3` conversion utilities as `MADE: I0-I1 / E0,E3`), while optionally documenting individual components and source files underneath.

> **Note:** You do not need to format complex disclosures by hand; the accompanying **Interactive Badge and Disclosure Builder** can automatically generate multi-level scores, badges, component breakdowns, and file header tags.

### 4.1 Single-Rating Formats

1. **Shorthand Format:**
   Start with the `MADE:` prefix, then separate the Ideation (`I`) and Execution (`E`) levels with a space, a forward slash (`/`), and a space.
   - Example: `MADE: I1 / E0`

2. **Expanded Human-Readable Format:**
   Start with a shorthand rating, then append the parenthesized `Ideation:` and `Execution:` titles immediately afterward, separating the two clauses with a **semicolon** (`;`):
   - Example: `MADE: I1 / E0 (Ideation: Assisted; Execution: Unassisted)`

### 4.2 Multi-Component Projects

When a project contains multiple components with different AI involvement levels, combine all applicable levels within each category from lowest to highest (`0` to `4`). Always include the letter (`I` or `E`) before every number.

- **Discrete Levels:** When components use non-consecutive levels with nothing in between, list only the levels used, separated by a **comma** without spaces:
  - Example: `MADE: I1 / E0,E3`
- **Contiguous Ranges:** When components span consecutive levels with no gaps (such as adjacent levels `I0` and `I1`, or every level from `E0` through `E2`), always join the first and last level with a **hyphen** rather than commas:
  - Examples: `MADE: I0-I1 / E0` or `MADE: I1 / E0-E2`
- **Combined Categories:** Ideation and Execution can apply commas and hyphens independently. (Both can be combined within a category if needed, such as `E0-E1,E3`):
  - Example: `MADE: I0-I1 / E0,E3`

When writing multi-component ratings in the expanded format, append the applicable level titles in ascending order separated by commas after each category label, such as: `MADE: I0-I1 / E0,E3 (Ideation: Unassisted, Assisted; Execution: Unassisted, Directed)`.

### 4.3 Component-Level Breakdown

Whenever a project includes multiple components with different ratings, authors are encouraged to include a brief component breakdown where each component declares both its Ideation level and its Execution level:

```markdown
AI Disclosure ([MADE](https://madespec.org/)): `MADE: I0-I1 / E0,E3`
- **Core Application Engine (`I0 / E0`, Ideation: Unassisted; Execution: Unassisted):** Designed and hand-coded 100% by the human author with zero AI involvement.
- **Data Import & Conversion Utilities (`I1 / E3`, Ideation: Assisted; Execution: Directed):** Algorithms designed by the author (`I1`), with code generated by an LLM from detailed human specifications and verified by hand (`E3`).
```

Or for a creative publication or album:

```markdown
AI Disclosure ([MADE](https://madespec.org/)): `MADE: I0-I1 / E0,E2`
- **Novel Manuscript & Dialogue (`I1 / E0`, Ideation: Assisted; Execution: Unassisted):** Plot and prose written 100% by the author (`E0`), using AI only for historical period research (`I1`).
- **Chapter Header Illustrations (`I0 / E2`, Ideation: Unassisted; Execution: Hybrid):** Character line art drawn by hand (`I0`), paired with AI-assisted background textures (`E2`).
```

### 4.4 Per-File Source Code & Asset Metadata Headers

To prevent individual hand-crafted files, manuscripts, or digital assets from being misattributed to AI (or vice versa) when viewed in isolation, authors may place a `MADE:` line tag in source file headers, document frontmatter, or asset metadata comments. Because a header tag describes how a single file or asset was made, it specifies a single Ideation level and a single Execution level:

**Python / Shell / YAML / Makefile / Markdown / Text Metadata:**
```python
# MADE: I1 / E1 (Ideation: Assisted; Execution: Assisted)
```

**C / C++ / Rust / Go / JavaScript / C#:**
```c
// MADE: I1 / E3 (Ideation: Assisted; Execution: Directed)
```

**Assembly (`.asm`, `.inc`, `.s`):**
```nasm
; MADE: I0 / E0 (Ideation: Unassisted; Execution: Unassisted)
```

**HTML / XML / SVG Artwork / EPUB / XMP Metadata:**
```html
<!-- MADE: I0 / E0 (Ideation: Unassisted; Execution: Unassisted) -->
```

### 4.5 Optional Tool & Model Attribution

Creators who want to note which specific AI tools or models were used can optionally list them in square brackets at the end of any standalone rating or file header tag, separated by commas:

```markdown
# Example 1
MADE: I1 / E2 [Claude 3.5 Sonnet, Midjourney v6]
# Example 2
MADE: I1 / E3 (Ideation: Assisted; Execution: Directed) [GPT-4o]
```

### 4.6 Machine Verification

For the complete formal syntax rules, see the RFC 5234 / RFC 7405 ABNF grammar in [`MADE-GRAMMAR.abnf`](https://github.com/MobyGamer/MADE-specification/blob/main/MADE-GRAMMAR.abnf).

---

## 5. Licensing & Governance <!-- nav: Licensing -->

MADE is free to use. The **specification prose** is licensed under **[CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)**, and **everything else** (ratings, badges, templates, header tags, and software code) is dedicated to the public domain under **[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/)** (see [`LICENSE`](https://github.com/MobyGamer/MADE-specification/blob/main/LICENSE) for full details):

1. **Everything Else (`CC0 1.0 Public Domain`):**
   Assigning MADE ratings, embedding badges, copying disclosure templates or `MADE:` header tags, and using, modifying, or redistributing all accompanying software scripts, regular expressions, and builder code (`scripts/sync_spec.py`, `scripts/sync.bat`, and the builder CSS/JavaScript in `docs/index.html`) are completely free of restrictions.
2. **Specification Prose (`CC BY-ND 4.0`):**
   The normative specification text (`MADE-SPECIFICATION.md`, the specification prose in `docs/index.html`, `MADE-GRAMMAR.abnf`, and `README.md`) is licensed under `CC BY-ND 4.0`. Republishers may distribute the specification verbatim, but may not modify the definitions of `I0` through `I4` or `E0` through `E4` while calling the resulting scale MADE.

> **Express Permission Addendum:** Notwithstanding Section 3(a)(4) of `CC BY-ND 4.0`, the Licensor grants perpetual, irrevocable, royalty-free permission to: (1) translate and distribute the specification in any natural language, provided the translation preserves the canonical `I0` through `I4` and `E0` through `E4` identifiers and definitions, identifies itself as a community translation, and links to the canonical English specification URI; (2) quote and display unmodified level titles and definitions in user interfaces, tooltips, and documentation; and (3) publish separate, externally authored extension profiles that add auxiliary metadata fields without altering `I0` through `I4` or `E0` through `E4`.

---

## 6. Questions and Answers <!-- nav: Q&A -->

### If I use an AI tool that only checks or cleans up my work and doesn't create anything new, would I still be obligated to disclose it?
While MADE does not provide legal advice and international rules differ, major regulatory frameworks generally draw the same boundary. Under the European Union AI Act (Regulation (EU) 2024/1689, Article 50(2)), AI systems that "perform an assistive function for standard editing" or do not substantially alter the input data or its semantics are exempted from synthetic-output marking requirements. Similarly, the United States Copyright Office registration policy (88 FR 16190) establishes that applicants are only required to disclose AI-generated content that exceeds *de minimis amounts*; using AI merely as an assistive tool to edit, touch up, or format work that remains human-authored does not require disclosure. However, this distinction changes once a tool *synthesizes novel material* that goes into the finished release, such as generative inpainting of new visual elements, rewriting passages, generating code, or resynthesizing vocal takes.

MADE does not evaluate or dictate how an author chooses to measure or disclose their level of AI usage. That said, an AI tool used strictly for diagnostics, proofreading, or corrective signal cleanup (such as denoising, dynamic EQ, or pitch correction) would generally be classified as `E1`, whereas tools that do not modify the output signal remain `E0`.

### Which other AI disclosure standards separate Design from Execution just like MADE, but provide even more functionality?
With at least [14 competing standards](https://xkcd.com/927/) for AI disclosure in circulation, as of publication there are at least two specifications that allow separating conceptual design from execution while providing additional specialized features:

[AI-DECLARATION.md](https://ai-declaration.md/) is more comprehensive than MADE, providing extensive features relevant to software development: a formal machine-readable YAML specification, tracking AI involvement across six discrete software lifecycle processes, and granular path-based component mappings. However, you may still prefer MADE if your work spans non-software disciplines like creative writing, art, and music, or if you prefer a compact human-readable shorthand (such as "`MADE: I0 / E2`").

The [AI Attribution Toolkit](https://aiattribution.github.io/) has multiple orthogonal declarations, allows for independent disclosure of design and execution, and is applicable to non-software works. Attributions are represented as tagged shorthand, such as `AIA Ph SeCe Hin R v1.0`. They offer [a tool to expand attributions back into natural language](https://aiattribution.github.io/interpret-attribution).

### Does MADE align with disclosure rules on commercial platforms?
Mostly yes. Major digital storefronts already draw a practical line between assistive workflow tools and directly generated output. Amazon Kindle Direct Publishing (KDP) exempts AI-assisted brainstorming, outlining, and grammar editing from disclosure, while requiring authors to declare AI-generated text and images. Medium similarly permits AI-assisted outlining, brainstorming, and editing without disclosure, while requiring upfront transparency for AI-generated text and images. Valve's Steam Content Survey focuses disclosure on pre-generated or live-generated player-facing assets. MADE mirrors these policies by letting creators distinguish assistive tools from generative execution across individual components, without over-reporting routine operations as "AI generation".

### Does MADE compete with cryptographic provenance standards like C2PA (Content Credentials)?
No, because C2PA and MADE solve different problems. C2PA embeds cryptographic assertions inside binary files to verify editing history and tool provenance, while MADE is used to self-declare how much AI was involved in the creation of an asset.

### If I prompt an AI tool with my own original idea, can I use `I0` (Unassisted) Ideation?
`I0` is meant to represent unassisted ideation; a wholly original idea developed in concrete detail without AI consultation. `I0` means you personally originated the structure, plot, composition, or architecture (whether planned upfront or discovered iteratively while working) without relying on AI to generate conceptual elements. Simply entering a short prompt and letting an AI generate the underlying structure, details, or creative direction is `I3` (Directed) or `I4` (Autonomous) Ideation, not `I0`.

---

## 7. Authorship & Provenance <!-- nav: Authorship -->

The MADE standard was created by Jim Leonard (<mobygamer@gmail.com>) to provide programmers, writers, visual artists, musicians, and independent creators with a human-readable self-disclosure standard that distinguishes conceptual design from tangible production.

---

## 8. Notes & References <!-- nav: none -->

[^1]: Examples of single-spectrum or single-label AI disclosure frameworks include the [REAL Rating](https://www.realgoodai.org/real-rating), the [AI Assessment Scale](https://aiassessmentscale.com/), [W3C's AI Content Disclosure for HTML](https://w3c-cg.github.io/ai-content-disclosure/#disclosure-values), and [RAID - Responsible AI Disclosure](https://responsibleaidisclosure.com/).
