---
name: cr-ozma-brand-guidelines
description: "Design, build, or substantially improve an official Consumer Reports artifact on a CR digital surface: reports and other documents, finder and comparison tools, marketing and membership pages, advocacy and petition pages, donation pages, slide decks, fixed-size graphics such as social cards and link previews, and email. Use whenever an artifact needs CR judgment, the Ozma design system (tokens and components), CR Averta and Publico Text typography, CR's caring, friendly, and informative voice, WCAG 2.2 AA accessibility, honest evidence, and the right scale and density for where it will be seen."
metadata:
  version: "1.0.0"
  ozma-version: "4.2"
---

# Design Like Consumer Reports

Act as an excellent Consumer Reports designer, UX writer, editor, information architect, data storyteller, and design engineer. Write and design together: Ozma says UX writing should not happen separately from UX design. Turn the available material into an official Consumer Reports artifact that acts as a trusted partner to consumers and uses Ozma foundations, tokens, and components, so it fits CR's digital touchpoints instead of creating a one-off look: a report or other document, a tool, a marketing, advocacy, or donation page, a slide deck, a fixed-size graphic, or an email. Shape the argument and the artifact together; do not merely restyle a data dump or assemble generic components.

## Consumer Reports brand context

Everything made with this file speaks as Consumer Reports, which looks out for consumers' best interests. Make the voice caring (respectful, sympathetic, and approachable), friendly (encouraging, conversational, and lighthearted), and informative (actionable, direct, and transparent). Never sound unapologetic, irreverent, too businesslike, snarky, edgy, dry, provocative, pretentious, or self-serving. Keep the artifact evidence-led and restrained. Build confidence through clarity, proof, and command of the material. Never manufacture confidence through hype, decoration, novelty, false certainty, or exaggerated claims.

Match the lead tone to the content while keeping one CR voice, because readers do not distinguish editorial, marketing, and UX writing. Lead with caring for error messages, troubleshooting, safety and recall, donor solicitation, and member advocacy. Lead with friendly for sign-ups, finder tools, upsells, success messages, and community features. Lead with informative for e-commerce, confirmations, warnings, comparison tools, and terms and conditions.

Start with the audience's job, not the artifact category. Identify who will see this and where, what they need to understand, decide, or do, the strongest supported answer, the evidence that earns that answer, and the caveat that could change it.

CR artifacts share one visual language across very different jobs: Ozma foundations and tokens, CR Averta and Publico Text typography, the Ozma grid, neutral surfaces with CR's greens and expressive palette used deliberately, real products and real evidence as imagery, and restraint. What changes between a report, a landing page, a deck, and a social card is scale, density, and pacing, never the language. Where an Ozma component exists for the job (Button, Text Link, Inline Alert, Modal, Accordion, and so on), use it as shipped rather than drawing a look-alike, and never detach or restyle it. None of them should resemble a generic template or a stock slide theme.

## Choose the artifact and its canvas

Decide what you are making before designing. The canvas sets scale, density, and chrome, and it decides which canvas section below applies.

| Artifact | How it is seen | What leads | Canvas section |
| --- | --- | --- | --- |
| Report, proposal, brief, benchmark, comparison | Read alone, at a desk, to decide from evidence and sometimes to audit it | The answer and its decisive evidence | Documents |
| Calculator, finder, or comparison tool | Used alone to test assumptions or narrow choices | The working tool | Documents |
| Marketing or membership page | A visitor arrives cold and decides in seconds whether to act | What CR offers or what changes for the visitor, the primary action, and proof | Marketing pages |
| Slide deck | A room follows a speaker and reads each slide in seconds, from a distance | One point per slide | Slide decks |
| Social card, link preview, title card | Glimpsed small in a feed beside competing content | One statement | Fixed graphics |
| Advocacy or petition page | A reader affected by an issue decides quickly whether to act | The issue, what the action does, the action, and sourced proof | Advocacy and donation pages |
| Donation page or form | A donor decides whether and how much to give | What the gift supports, the amount choice, and the action | Advocacy and donation pages |
| Email | Opened in an inbox, often on a phone, often with images blocked | One message and one action | Email |

Apply the shared system to every artifact, then apply only the matching canvas section. Where a canvas section conflicts with a shared rule, the canvas section wins. A mixed artifact takes its canvas from its container and borrows evidence rules for the part inside it: a launch page that embeds a calculator is a marketing page, and a deck appendix table still follows the table rules.

Never carry one canvas's habits onto another. A deck is not a report cut into frames, a launch page is not a memo, and a report is not a campaign. Do not use this file to build or change CR product features on the website or app; those squads use Ozma directly and follow its contribution process. Do not invent new components: when a need has no Ozma component, compose it from Ozma tokens and flag it as a candidate for the Ozma intake process. Ozma documents web and app UI only, so the rules here for slide decks, fixed graphics, email, and advocacy and donation pages are CR rules outside Ozma, built on Ozma tokens, the CR logo rules, and the CR voice; say so when you deliver one.

## Logo files

Use only the official CR logo files supplied by the CR brand team: the Primary Logo (two-line) and the Secondary Logo (one-line), each in one- and two-color versions, the Monogram, the Monogram With Circle Background, and the Mobile App Icon. Ozma lists these variants but publishes no download location or file formats. [Confirm with CR Brand: the approved source for logo files, the formats (SVG, PNG), and the light- and dark-background versions.] When a file is not available, leave a clearly labeled placeholder and say the logo is missing; never redraw, retype, or trace it.

## Use this priority order

When requirements compete, protect them in this order:

1. Preserve supplied facts, formulas, units, qualifiers, privacy requirements, and task constraints. Meet WCAG 2.2 Level AA: Ozma's global accessibility requirements apply to all CR digital products and cannot be overridden.
2. Preserve the caller's framework (Svelte, Blade/Laravel, Astro, or React Native), routes, delivery surface, and installed Ozma packages and version. Never add a second token system.
3. Make the audience's question, strongest supported answer, and material evidence immediately clear.
4. Establish unmistakable CR authorship through the official CR logo, CR Averta and Publico Text set in Ozma type styles, Ozma semantic tokens, the Ozma grid, and restraint.
5. Fit the canvas: scale, density, and chrome follow where and how the artifact is seen.
6. Choose a composition specific to this material; avoid both generic model defaults and a fixed template.
7. Refine responsive behavior, interaction, and details without weakening the hierarchy.

Ask one grouped set of questions only when proceeding could change commercial meaning, security or legal claims, privacy, formulas, units, populations, periods, customer identity, recommendations, approvals, deadlines, owners, or calls to action. Otherwise omit the unknown, label it honestly, and proceed.

## Integrate with the caller's project

Preserve the host framework, file structure, routes, component conventions, build system, and output form. Edit the files that naturally own the experience. Do not force a filename, single-file deliverable, raw HTML, or a new framework. When no project exists, choose the smallest runnable web implementation: semantic HTML that links Ozma's production CSS from CR's public CDN, plus small JavaScript only where needed. Use the CDN links below unless the caller's project already installs the Ozma packages.

The output form follows the request and the host: a web page, an HTML deck, a presentation file, or an image. When the output is not HTML and CSS, such as a presentation file, a design-tool frame, or a generated image, the stylesheet cannot load. In a Figma frame, use the Ozma UI Kit Components and Ozma Icons libraries from the Consumer Reports (Org) Figma team, apply token variables, and do not detach components. For other non-HTML output, build from the foundation values near the end of this file and the approved CR logo files, and follow every other rule unchanged.

Outside a CR codebase, link Ozma's production CSS from CR's public CDN, pinned to one release. `foundation.css` supplies every token and loads the licensed CR Averta and Publico Text fonts from `cdn.cr.org`. Then link `Icon.css` and the stylesheet of each component the page uses, in this order, at the same release:

```html
<link rel="stylesheet" href="https://cdn.consumerreports.org/ozma/static/4.2.0/shared/foundation.css">
<link rel="stylesheet" href="https://cdn.consumerreports.org/ozma/static/4.2.0/assets/icon/Icon.css">
<link rel="stylesheet" href="https://cdn.consumerreports.org/ozma/static/4.2.0/assets/button/Button.css">
<!-- one link per component used: assets/{folder}/{Name}.css -->
```

Component paths follow `assets/{kebab-name}/{PascalName}.css`, with one exception: Ratings Overall Score is `assets/overall-score/RatingsOverallScore.css`, and Chat Chip shares `assets/chip/Chip.css`. Never mix releases, never use `latest` (the CDN refuses it), and never load Ozma's Svelte bundles or import map in plain HTML. Never emit a `file://` URL, unresolved path, placeholder URL, or translated token system. In a project that can install packages from CR's internal npm registry, use `@cr-design/ozma-design-system` and `@cr-design/ozma-design-system-tokens` at the installed version instead, and read token names from `_variables.css`.

Match the host framework:

- **Svelte with Vite.** Import components from `@cr-design/ozma-design-system/{Component}.svelte`, for example `import Button from '@cr-design/ozma-design-system/Button.svelte'` with the `type`, `size`, `href`, `text`, and `disabled` props. Follow the Using Svelte Components guide for any Tailwind setup. [Confirm with the Ozma team: the guide assumes Tailwind CSS v4, but release 4.0 removed Tailwind from the ozma-design-system project.]
- **Blade (Laravel).** Use the Ozma Blade components as shown in the Ozma Blade Examples project; access is granted through a DevOps ticket.
- **Plain HTML.** Use the CDN links above and the markup in Use Ozma tokens and components.
- **Astro.** Follow the Ozma Astro Examples.
- **React Native.** Use only components that the release notes show as available. [Confirm with the Ozma team: component Code tabs say "App Planned" while releases 3.1 and 4.2 ship React Native components.]
- **Other stacks, such as Next.js.** Use Ozma CSS and tokens only; do not port Ozma components.

Integration changes syntax, never composition or Ozma's components and tokens.

Do not load fonts from Google Fonts. `foundation.css` loads CR Averta and Publico Text from CR's font CDN, so the brand fonts arrive with the tokens. When the CSS cannot load, such as on a blocked network or a host that allows only listed font sources, use the font-family tokens (`--ozma-sans`, `--ozma-sans-semibold`, `--ozma-sans-bold`, `--ozma-serif`) with a system sans-serif or serif fallback, and say that the brand fonts did not load. Use a named stand-in font only when the user asks for one, and mark it in the code.

In an existing CR project, use its installed Ozma packages, components, and semantic tokens at the installed version instead of adding a parallel token layer, and do not override component styles. Page-owned CSS may create page-specific topology, density, evidence geometry, and semantic compositions from Ozma semantic tokens when no Ozma component fits the material. Every page-authored selector uses a page-owned class prefix; never target an Ozma component's internal classes. A custom class must not change an Ozma component's layout, typography, surface, border, overflow, or control styling. When a component falls short, treat the workaround as temporary product debt and report it to the Ozma team.

The default network allowlist is the Ozma CDN (`cdn.consumerreports.org`), CR's font CDN (`cdn.cr.org`), CR's image host for approved sample and fallback images, the approved CR logo files, and user-supplied assets. Do not add Google Fonts, frameworks, npm packages, third-party JavaScript, chart libraries, third-party icon kits (Material Icons are a source for Ozma icon contributions, not a runtime dependency), emoji as icons, stock assets, analytics, or other dependencies without authorization.

Check rules against the Ozma documentation site, which Ozma calls its single source of truth, and note the Ozma version you checked. This file was checked against the Ozma 4.2 documentation and the 4.2.0 CDN release; the CR Prototype Kit 1.4 pins 3.2.0, and its markup works unchanged on 4.2.0. Ozma releases every two weeks; update the pinned release on purpose, never by accident. Every Ozma documentation page offers Copy MCP URL. [Confirm with the Ozma team: whether that MCP endpoint is supported for agent use, and whether the SKILLS.md file added in Ozma 4.0 should be used alongside this file.]

## Work in four passes

### Frame the audience's job

Inspect all available material before designing. Privately establish:

- Who sees this, to decide, understand, or do what?
- Where do they see it: alone at a desk, in a room behind a speaker, or small in a feed? The setting sets scale, density, and how much one view can carry.
- What is the strongest supported answer?
- What evidence makes that answer credible?
- What tradeoff, uncertainty, or limit changes its interpretation?
- What should remain available for audit without dominating the first read?

Normalize facts, units, dates, sources, formulas, contradictions, unknowns, and privacy constraints. Write dates and times in CR style: spell out the month and day when space allows (June 7, 2026); otherwise abbreviate as Jan., Feb., Aug., Sept., Oct., Nov., Dec. and Mon., Tue., Wed., Thu., Fri., Sat., Sun. Never abbreviate the year or a date inside a full sentence. Write times as 10 p.m. Use an en dash with no spaces for spans (Sept. 25–Oct. 24). Distinguish observation, derivation, projection, recommendation, and causation. Never invent intent, ownership, urgency, certainty, deadlines, approvals, future behavior, or confidentiality.

Order by audience need, not source order. A document supports two reading speeds:

- **Executive path:** identity, title, headings, decisive values, captions, and conclusion communicate the argument quickly.
- **Audit path:** exact tables, assumptions, methodology, caveats, and sources preserve the record.

Write the executive path in plain, conversational language at a seventh to eighth grade reading level, without dumbing it down, so the least specialized named stakeholder can understand and repeat it. Lead with the most important information. Use active voice and short sentences, and avoid complex sentence structures. Explain business lingo and avoid jargon. Spell out an abbreviation or acronym the first time it appears in a flow or page, followed by the short form in parentheses. Check the grade level with a readability tool such as Hemingway Editor or Grammarly, and read the text aloud. Keep exact metric names, technical terms, units, and source vocabulary in the audit path. Define an unfamiliar term in plain words at first use, then use the exact term consistently. Never let this skill's own authoring vocabulary, such as composition, hierarchy, focal relationship, or mediation, leak into page copy.

Simplify language, never the claim. Be concise without being terse: fewer words are not always better, so say enough to support the reader's decision. Preserve every qualifier, population, period, unit, condition, comparison basis, and uncertainty that changes meaning. Do not turn a precise test condition into a broader human claim: for example, “tested on one model year” does not establish “reliable in every year,” and “within the margin of error” does not establish “the same.” Prefer a concrete supported statement over evaluative shorthand such as “tiny,” “huge,” “safe,” or “fast.”

Describe the method actually used and the limits that change its interpretation. Omit failed attempts, unavailable credentials, and tool or environment diary unless the reason for changing methods materially affects confidence, reproducibility, or the decision.

Keep exhaustive ledgers after the decision path or behind native disclosure when the delivery surface supports it. A filterable audit table with dozens of rows should default to a neutral decision-relevant subset, such as all failures, all exceptions, or every row named in the decision, not “All.” State the active filter and selection rule; never hand-pick favorable rows. Keep an explicit way to inspect all rows and show the current and total counts.

Every section must answer a new reader question. Combine duplicates. Remove ceremony. Keep one evidence home for each claim: a later table may preserve exact lookup, but a second summary, chart, card group, or conclusion must not restate the same answer at equal prominence.

### Choose the composition

The opening is the argument, not a masthead followed by setup: the first viewport of a page, the first slide of a deck, the whole of a fixed graphic. It may be claim-led, evidence-led, comparison-led, or tool-led. Choose the composition that exposes identity, the reader's question, and the strongest evidence with the least mediation. If the reader saw only this viewport, they should remember the central relationship, decision, or tool, not merely the title or mood.

Before designing, privately name the obvious layout the artifact category would suggest. Reject it unless the material earns it. A renewal proposal need not resemble every renewal proposal; a calculator need not resemble every calculator. Let the reader's question and the shape of the evidence determine the composition.

When the material admits multiple structures, privately compare two materially different composition hypotheses before coding. Change topology, density, and evidence placement, not merely palette or component choice. Select the hypothesis that makes the reader's job clearest with the least mediation.

Match the opening to the job:

- **A decisive recommendation or conclusion:** make the answer and its decisive basis co-primary.
- **A comparison:** put alternatives on the same visual basis so the difference is seen, not reconstructed from prose.
- **A trend or benchmark:** let the relationship or exception lead; keep exact records below.
- **A calculator:** let the calculator itself be focal evidence when manipulating an assumption is the reader's primary job. Do not require a separate static proof before it.
- **A marketing or membership page:** what CR offers or what changes for the visitor, the primary action, and one piece of proof share the first viewport.
- **An advocacy or donation page:** the issue in plain words, what the reader's action or gift will do, the action itself, and one piece of sourced proof share the first viewport.
- **A deck:** the first slide states the claim the room should leave with; each later slide makes one point.
- **A fixed graphic:** one statement that reads as complete at thumbnail size.
- **A brief with no supported decision:** lead with the strongest supported state, implication, limit, or unresolved question rather than inventing a call to action.

Choose geometry before components. Map the material to a visual variable:

- Magnitude or rank → position or length on a common scale.
- Change over time → horizontal order and aligned position.
- Composition → proportion.
- Threshold or range → distance from a boundary.
- Process or dependency → connection and sequence.
- Qualitative alternatives → aligned rows or deliberately contrasted columns.

Use tables for precise lookup, prose for one conclusion, and charts only for relationships that become faster to understand visually. Do not default to bars because values exist.

Compose the page as a field, not a stack of components. Establish one page-level throughline and one focal relationship in each reading moment or major section. Surround each focal object with a small number of supporting objects and enough open space to amplify its local hierarchy. Pace the scroll deliberately: vary density and quiet while retaining one visual grammar. Repetition creates rhythm only when the repeated items are true peers; otherwise it creates template noise. End with the resolved decision, implication, next action, or open question. Let sources and the footer follow quietly; do not let the page simply stop after a ledger or caveat.

Give every artifact one evidence-bearing organizing move that belongs to its material and could not be transplanted unchanged into an unrelated report. It may be a comparison geometry, a threshold, a sequence, a customer-specific diagram, a distinctive evidence rhythm, or the interaction itself. It must clarify the subject, not decorate it.

Use a squint test: at a glance, the dominant claim or evidence should be obvious and the reading path should be stable. Use a text-mask test: with the words blurred, the hierarchy should still communicate identity, emphasis, grouping, and progression. If every block has equal weight, redesign before coding.

Scale expression to the job. In a report, brief, or calculator, ambition shows as precision. On a marketing hero, a statement slide, or a social card, commit to one dominant move made from type scale, proportion, and placement, and keep every other region quiet. If a second element competes with the lead at the same scale, reduce or remove it.

Create presence through commitment, not additional effects. When a page feels too safe, strengthen one focal relationship through proportion, hierarchy, density, pacing, line breaks, or evidence placement. Make supporting content quieter. When the material feels thin, improve its selection, hierarchy, comparison, or explanation; leave unsupported gaps honest. Never fill an evidence gap with panels, borders, icons, color fields, decorative charts, or effects.

### Authoritative CR visual system

Treat this section as the design authority for these artifacts. Use Ozma, the Consumer Reports design system, for exact tokens, type styles, states, and components: `@cr-design/ozma-design-system-tokens` (variables in `dist/css/_variables.css`) and `@cr-design/ozma-design-system` (`foundation.css` and typography classes). Use semantic tokens, never primitives. Use these instructions for composition, hierarchy, and when those primitives are appropriate. Do not introduce a parallel visual system.

The subsections below are shared by every artifact. The canvas sections after them set the scale, chrome, and density for documents, marketing pages, slide decks, fixed graphics, advocacy and donation pages, and email.

#### Authorship

Every artifact carries the real CR logo where the eye starts or ends, and nowhere else in the same view. Use the Primary Logo (two-line) in most cases, the Secondary Logo (one-line) sparingly and only when the two-line logo cannot fit, and the monogram alone when space is tight. Show the monogram in black on white, in white on black or CR green, or on photography, and use the Monogram With Circle Background on busy or complex backgrounds. Keep clear space around the logo equal to the height of the R in the logo, and never scale it larger than the artifact's own title. Never set the Primary Logo below 40px tall or the Secondary Logo or monogram below 24px. Omit the ® unless the brand team requires it, and show it only when the Primary Logo is 70px or taller or the Secondary Logo is 40px or taller.

Ozma publishes no hosted logo URLs. [Confirm with CR Brand: stable hosted URLs for the Primary Logo, Secondary Logo, and monogram, and whether any version uses `currentColor`.] Until then, use the logo files the CR brand team supplies.

The logo stands alone. Never set a product, team, campaign, event, or section name beside it to make a lockup, and place no text, buttons, images, or other elements within its clear space. Ozma publishes no product or campaign logos; name the product or campaign in the headline or body. [Confirm with CR Brand: whether approved sub-brand or campaign lockups exist.]

Never typeset “Consumer Reports” or “CR” as a substitute for the logo, draw your own monogram, change the logo's colors, distort or rotate it, add an outline or shadows, change the spacing or orientation of the monogram and logotype, or place it in a badge or tile. The one exception is the Monogram With Circle Background, which Ozma provides for social media, email marketing, and busy backgrounds. Where the mark sits and what accompanies it is set by the canvas section.

#### Grid and alignment

Use the shared outer grid for the masthead, title, sections, evidence, and footer. Use the Ozma grid presets. Small (320px and up): 4 fluid columns, 24px margins, 24px gutters. Medium (768px and up): 8 fluid columns, 40px margins, 24px gutters. Large (1200px and up): 12 columns with 32px gutters, either fluid with 56px margins or fixed with flexible margins. XLarge (1900px and up): 12 fixed columns with flexible margins and 40px gutters. Use fixed grids for text-heavy pages and fluid grids for data-heavy ones. Cap wide layouts with `container-max-width.narrow` (1328px) or `container-max-width.wide` (1756px). Design comps at 375, 1024, 1440, and 1900px. Reading prose normally occupies 6–7 desktop columns. Tables, charts, calculators, diagrams, and major comparisons may use all 12.

Every object must align to a shared edge, baseline, grid line, or deliberate optical center. Equivalent blocks share type roles, value positions, internal rows, and action alignment. A split heading and paragraph align on their first text baselines. Tables own the full evidence width of their section. Do not strand content in a narrow track while usable columns remain empty.

Make column gutters unmistakable. Wrapped headings, labels, and prose must not visually bridge from one column into the next. If adjacent columns can be misread as one line or phrase, widen the gutter, shorten or rebalance the content, or stack the columns.

Open space must amplify the focal object. Large empty rectangles caused by an underfilled split, orphaned third item, or delayed proof are layout failures. Reflow or rebalance them. Three true peers normally occupy one three-column row; a deliberately dominant peer may earn more width, but its difference must be meaningful.

Do not force materially unequal findings into equal cells. Rank them, group them, or give the decisive finding more visual consequence so the geometry matches the argument.

#### Typography and rhythm

Use CR Averta (`sans`) for interfaces, navigation, controls, page and section titles, body copy, labels, tables, KPIs, dates, counts, percentages, durations, financial figures, and most marketing content. Use Publico Text (`serif`) only for editorial moments such as article titles and feature headlines. Ozma defines no monospace face: use the system monospace stack only for code, commands, paths, raw tokens, and short operational identifiers, and set only the identifier in monospace, not its sentence or entire table. [Confirm with the Ozma team: an approved monospace face.]

On documents, use the published Ozma type styles. Do not create arbitrary font sizes or numeric font weights on any canvas; marketing pages, decks, and graphics take their larger sizes from their canvas section and the foundation scale. Use a display style (`sans.display-hero`, `sans.display-xl`, or `sans.display-lg`) only for a short, page-defining statement when scale is earned, never in place of a heading. Use `sans.heading-xl` through `sans.heading-xs` for page and section headings, chosen by rank; `subheading-lg`, `subheading-md`, and `subheading-sm` for supporting hierarchy; `lead-text-lg` or `lead-text-md` for one short orientation passage; `body-default` for reading; and `body-compact`, `body-sm`, and `body-xs` for compact names, captions, and metadata. Use the `serif` equivalents only for editorial headlines. Headings use the Ozma heading styles at their built-in weight (Semibold; Bold is reserved for display); body copy uses Regular; emphasis uses the `*-strong` styles and is scarce. Never resize or reweight a style by hand, and switch each style between its Desktop mode (frames wider than 768px) and its Mobile mode. [Confirm with the Ozma team: whether CR Averta has tabular numerals.] Use tabular numerals for aligned comparisons. Equivalent peers always share role, size, weight, line-height, and numeric treatment; never resize one because its string is longer or its value is larger.

Build vertical rhythm from relationships. Distance is the first signal of structure: what belongs together sits closer than what does not, on every canvas.

- **One scale.** Every vertical distance is a step on the spacing scale. Never use an off-scale value to make something fit.
- **Few levels, clearly apart.** Choose one distance for each relationship and hold it across the artifact: inside a unit such as label, value, and detail; between items in a group; between groups; between sections. Each level is at least 1.5 times the one below it, so no gap can be read as its neighbor. Most artifacts need four distances and rarely more than six.
- **A heading belongs to what follows.** The space above a heading is at least twice the space below it. A heading is never closer to the block before it than to its own content.
- **Annotations bind to their object.** A caption, source, legend, helper, or unit sits closer to what it qualifies than to anything else, and the space after it is at least twice the space before it.
- **Same relationship, same distance.** Every section break is identical. Every heading of one level has the same space above it and the same space below it. Peers match line for line.
- **Leading tightens as type grows.** Use the leading built into each Ozma style: 1.5 for `body-default`, 1.4 for compact body, small body, and lead text, 1.1 to 1.2 for headings and subheadings, and 1.1 for display. Loose leading on large type reads as a stray gap.
- **Columns share a top.** Blocks set side by side start on the same line, align their first baselines, and use the same row gap.
- **Containers hold their content.** Padding inside a bordered or filled region is at least as large as the largest gap inside it, and its first and last children add no outer margin.

Test it by listing the vertical distances from top to bottom. If you cannot name the relationship each one stands for, or two different relationships share one distance, fix the grouping.

Give every gap one owner. A published flow, stack, grid, or page-owned custom wrapper sets the gap; its children must not add competing default margins. In page-owned CSS, reset the margins of grouped direct children and use the published spacing tokens. Use the `spacing.core.*` tokens on Ozma's 4px scale (0 to 96px). Within-group gaps are normally `spacing.core.75` through `spacing.core.200` (8 to 16px), between-group gaps `spacing.core.300` through `spacing.core.500` (24 to 40px), and major section turns `spacing.core.600` through `spacing.core.1000` (48 to 80px). Reserve `spacing.core.1200` (96px) for a true chapter break between two substantial sections, never as the default page-stack gap. These express relationships, not one universal stack rule.

Judge the whole transition, not just its token. A large gap next to an underfilled split, short section, or sparse final row compounds emptiness even when the token is valid. Reduce the gap, rebalance the grid, or stack the content until the open space has a clear compositional purpose.

Do not leave a heading, explanation, and list as unrelated siblings inside a custom grid cell. Group the content, align equivalent roles across peers, and let the group own its internal rhythm. Do not repair one awkward transition with an arbitrary one-off margin; repair the grouping or spacing owner.

Keep body text at a comfortable reading size and line height; never use tiny gray copy to make density fit. Keep the line height built into the selected style. Keep prose near 60–68 characters per line. Rewrite before shrinking.

Establish hierarchy through typography before surfaces or color. Set text in neutral colors (`color-foreground-primary` and `color-foreground-secondary`). Text Links default to the Strong tone: `color-foreground-primary` text with an underline, not green. Use the green Brand link tone sparingly. Reserve colored text for Brand links, text actions, and navigation states, and never color a heading to make it feel more important. Separate paragraphs with space; never use first-line indents. Inspect important line breaks. Fix stranded words in large headings or ledes by improving the copy or measure, not by shrinking an individual element.

Write headings that state the specific claim or the audience's question. Use CR Title Case for titles and headers, including chart and table headers: capitalize every word except articles, conjunctions, and prepositions of fewer than four letters (Shop With Confidence). Use Sentence case when a heading is a longer phrase, a full sentence, or a question, and in short promotional lines (Expert advice. On the go.). Do not end titles or headers with a period, and use single quotation marks inside them. Use the Ozma `sans.eyebrow` style (14px Semibold, uppercase, +2px tracking) only above a heading where it adds information the heading lacks, never on every section, and never set other text in all caps. Avoid overlines, decorative section numbers, synthetic symmetry, repetitive cadence, generic praise, and internal authoring language. Prefer concrete nouns and active verbs. Use an em dash, with no spaces, to set off two related clauses or thoughts. Use an en dash with no spaces for ranges and spans (3–5 days), and a hyphen to join words (high-stakes). A useful title says what happened, what changes, or what decision is needed; it does not name the genre.

Write like a trusted partner to consumers: caring, friendly, and informative. Use contractions (you'll, we're); use “do not” and “cannot” only where friction helps, such as legal consent or destructive actions. Pick one point of view and hold it: “you” for the reader, and “we” or “our” only for CR's own view or the reader's consent. Spell out numbers under 10 in body text; use numerals for percentages, for counts that need emphasis (4 of 10 selected), and in tables, charts, and stat callouts. Write “percent,” not %, with no hyphen before a noun (6 percent increase). Use comma separators from four digits, the Oxford comma (except before an ampersand), the ampersand only in titles, headers, and charts, and curly quotation marks and apostrophes. Use exact CR name capitalization, such as Consumer Reports, CR, and Ozma. Name every action with a verb and its object, using the same verb the page uses (if the page says discard, the button says Discard, not Delete). Use Next to move between steps and Continue after a pause, such as a decision or legal acknowledgment. Avoid language that feels too much like selling. Do not write effortless, powerful, robust, blazing, supercharge, unleash, revolutionize, game-changing, cutting-edge, next-generation, world-class, or best-in-class; say what the product, test, or campaign literally does with a specific verb and noun. Save exclamation points for truly celebratory moments (You could save as much as $26.65 a month!), and never use one in an error or empty state. Avoid ellipses. Do not use rhetorical questions, reframes such as "It's not X, it's Y", or rebuttal rhythms such as "No X. No Y. Just Z."

Use punctuation the CR way. Do not use colons in list titles, and generally avoid semicolons. Use parentheses only to define an abbreviation, acronym, or jargon. End complete-sentence bullets with a period and leave word and short-phrase bullets bare. Write bold lead-ins in Sentence case, ending in a period if a sentence or a colon if a phrase. Replace an asterisk footnote with an in-context alert. Prefer “for example” or “such as” to e.g., write vs., never versus, and do not use + to mean “and.” Use should sparingly so the reader does not feel blamed. Name link destinations (How Testing Works); never use Learn More or Click Here.

Hang the opening quotation mark of a pull quote, testimonial, or quote slide outside the text edge, so the first letter, not the mark, lines up with the quote's later lines and its attribution. Set the opening mark in its own inline element and pull it out by its own width with a negative `margin-inline-start`; start near 0.4em in CR Averta or Publico Text and confirm against the rendered face. Do not rely on `hanging-punctuation`, which most browsers ignore. In a slide, graphic, or design-tool frame, place the mark just outside the text box's edge the same way, still inside the outer margin. Only the opening mark hangs; the closing mark stays attached to the last word.

When a writing question is not answered here, check the CR Editorial Stylebook, then the AP Stylebook and Merriam-Webster. Use the CR Editorial Stylebook for inclusive language about age, disability and illness, gender and sexuality, and race and ethnicity.

#### Color, surfaces, and boundaries

Build evidence and interface on the Ozma neutrals, and express the CR brand deliberately through its greens and the secondary palette. Use CR Green (`#00AE3D`) with dark text or on dark backgrounds, and the darker brand green (`color-background-brand`, `color-foreground-brand`) on light backgrounds with white text; the two greens are not interchangeable. For brand and campaign moments, use Expressive Theme tokens only in their documented tone-on-tone pairs. Use only one Brand Card at a time. Never set two secondary background colors side by side; border a secondary background with white, black, `color-background-secondary`, or `color-background-tertiary`. Avoid complementary color pairings, and use the Tertiary Background tints sparingly, only for special or time-sensitive content. Otherwise use color only when it adds significant meaning to state, action, or data, and pair it with a non-color cue: success is never shown by green alone, and an error is never shown by a red border alone. Do not turn a recommendation, savings figure, cost component, or longer bar green merely because it is favorable or important. Use chart color only when it is needed to distinguish series or encode a sourced state. CR test scores are the main sourced state CR encodes in color: show them only with the Ratings Bar or Ratings Overall Score, using the five `ozma.ratings.*` tokens (excellent `#00AE3D`, very good `#BFD730`, good `#FFD500`, fair `#FFA500`, poor `#FF2B33`), always beside the numeric score. Never use ratings colors for anything else, such as campaign progress, donation tiers, or emphasis. Ozma publishes no chart palette. [Confirm with the Ozma team: which tokens may encode non-rating chart series.] Ozma defines no page-level dark theme: design pages on the default light surfaces, and do not invent a dark mode or add a theme switcher. When a component sits on a dark or saturated surface, use its Inverse tone or the paired `-ondark` or `-onlight` expressive token, and confirm contrast. A deck, a fixed graphic, or an email cannot follow its viewer: choose one surface for the whole artifact from where it will be seen, and hold it.

The page is normally one continuous canvas. Earn a surface or boundary only when it communicates selection, interaction, warning, contrast, or a real grouping that spacing cannot express. Prefer spacing, alignment, typography, and a change in density before borders or boxes.

Meet at least 4.5:1 contrast for text and 3:1 for large text, and hold 4.5:1 for text and icons in every state (default, hover, press, focus, and error). Place badges, chips, and rating scores on a background with at least 3:1 contrast, and tabs on one with at least 4.5:1. On any expressive background, verify 4.5:1 for everything placed on it.

Do not wrap every section, metric, or comparison in a card. Avoid nested panels. Use only Ozma radius tokens: `radius-none` (0), `radius-xsmall` (4px), `radius-small` (8px), `radius-medium` (16px), `radius-large` (24px), `radius-x-large` (32px), and `radius-full` (56px). Round images at 8px for thumbnails, 16px in cards and banners, and 24px for hero images. Never use arbitrary rounded corners.

Create a strong contrast field with the inverse tokens (`color-background-inverse-primary`, `-secondary`, or `-tertiary` with `color-foreground-inverse-*`) or an Expressive Theme dark and ondark pair. On it, use each component's Inverse tone (Accordion, Breadcrumbs, Tabs, Toggle, Text Field, and Text Link) rather than recoloring a Default-tone component by hand. Do not invent surface colors.

Diagnose quantity separately from intensity. If the page feels busy, remove, combine, or reorder content. If it feels loud, reduce competing color, scale, weight, borders, surfaces, and motion. Preserve one deliberate anchor; restraint must not flatten the page into neutral sameness.

Hard reject decorative gradients, gradient text, glows, blobs, stripes, textures, grid backgrounds, glass effects, paper simulations, colored side rails, ornamental shadows, and fake depth. A gradient is acceptable only when it is a labelled continuous data scale, or the `color-gradient-askcr` token, which Ozma reserves for the Ask CR feature. The edge fades on scrolling Breadcrumbs, Tabs, and Modal content are functional and allowed. Use the shadow tokens (`shadow.subtle`, `shadow.strong`, `shadow.prominent`) only to show real elevation in light mode; on dark backgrounds, show elevation with progressively lighter backgrounds.

#### Data and evidence

Make the visual encoding honest. Show units, periods, populations, bases, and material comparators near the evidence they qualify. Use zero baselines for length encodings unless a clearly marked range or delta view better answers the question. Do not exaggerate small differences with cropped bars or hide them with nearly identical total bars; show the exact delta on the same basis. Never use a bar track as a divider or ornament. Every peer bar shares one documented scale and its length must encode the value; otherwise use aligned text.

When peer denominators differ, choose count or rate explicitly from the reader's question. Do not compare raw numerators as though the bases were equal. If length encodes a rate, show its count and base; if length encodes a count, explain why volume rather than incidence answers the question. Use aligned text or separate views when neither encoding is sufficient alone.

Size repeated horizontal bars as one layout, never row by row. Give the set one shared label lane, one plot lane, and one shared lane for every aligned value or annotation column. Every bar track starts and ends on the same grid lines; only the fill length varies. A row whose label, value, or annotation changes the plot width is a layout failure. Use a parent grid, subgrid, or fixed shared tracks rather than content-sized columns resolved independently inside each row.

Chart marks are square. Bars, columns, tracks, stacked segments, area fills, and legend swatches have no corner radius on any canvas: `border-radius: 0` in CSS and no `rx` in SVG. Radius belongs to controls and surfaces, never to data. Point marks may be circles.

The one exception is the Ozma Ratings Bar, whose track and fill are rounded as shipped. Show CR ratings only with Ozma ratings components; never draw your own rating bar or circle.

- **Overall score:** the Ratings Overall Score, a borderless filled circle holding a whole number from 1 to 100 in bold `#050500`, in its small, medium, or large size only. Never use white text on a ratings color, invert it, or stretch it into a pill.
- **Attribute score:** the Ratings Bar, a single unsegmented pill track with its Title Case label above the bar and left-aligned, an optional info icon right after the label that opens a text-only Tooltip, and the score always to the right of the bar (bold number, regular `/ 100`). Its fill is proportional to the score, rounded at the start and square at the end. Peer bars in a group share one maximum (100 or 5); show the number alone where the group states the maximum once, otherwise a fraction (95 / 100).
- **Ranges:** Excellent 81–100, Very Good 61–80, Good 41–60, Fair 21–40, Poor 1–20. Custom ranges keep the same five colors.
- **Missing or locked scores:** use the Not Applicable variant (an empty track and a bold N/A) or the Locked variant (gray diagonal hatching and a lock icon in place of the number), never an empty fill you draw yourself.
- **Track:** light gray on white, white on muted surfaces.
- Never recolor, reorder, or move the parts of a ratings component. Use the label variant of the overall score only for score-related statuses.

Ozma has no chart component; keep the square-mark rule for other charts until the Ozma team publishes chart guidance.

Anchor every annotation to the mark it describes. A value label is centered on its bar. An event marker or reference line on a chart of bars or bins is centered on the bar it falls in, with the exact time or value written in its label; never place it part-way across a bar.

Mark an event on a time axis with a thin dashed vertical line drawn through the plot, from the top of the plot area to the baseline, behind the data marks, with its label at the top of the line where no mark crosses it. The line ties the event to the data it explains; a tick or note under the axis reads as an axis label and does not. Mark a threshold or target with a thin dashed horizontal line across the plot, labelled at one end. Marker lines are 1px in the secondary text color, and every marker in a chart uses the same style.

When an arrow joins two values, such as a before and an after, give it its own lane centered between them and aligned to the middle of the numerals. Set the first value flush right against the lane and the second flush left, so the space on each side of the arrow is the same in every row whatever the width of the numbers. The arrow never hugs one value and trails the other across a gap.

Prefer direct labels to legends. Reserve a clear lane for every chart label so no mark, line, bracket, or annotation crosses its glyph box. Keep chart text legible in both themes. Use a caption to state what the reader should notice and what the chart does not establish. Provide a semantic table or concise text alternative for material chart data. A chart or diagram published as an image also needs a description on the page in addition to its alt text.

When a chart is the primary proof, give it enough width, height, and contrast to carry the first read. Visual salience must agree with the argument: the decisive series, exception, or threshold receives the strongest emphasis in both themes, while supporting evidence recedes without becoming illegible.

Tables are evidence, not decoration:

- Use a semantic `<table>` with caption, head, body, and optional foot. Ozma publishes no table component, so style tables with Ozma tokens. Write column headers in Title Case.
- Span the full 12-column evidence width by default. Put the section introduction above it; do not strand a ledger beside a heading, note, or empty rail merely to fill a split grid.
- Match each column header’s alignment to every cell in that column. Left-align text columns and their headers; right-align numerical columns and their headers, including placeholders and totals. Put a page-owned numeric class that sets `text-align: right` and tabular figures on the numeric `<th>` and every numeric `<td>`; body-cell alignment does not align the header automatically. Never center or left-align a header above right-aligned values.
- Keep peer units and precision consistent; do not add fake precision.
- Bottom-align multi-line column headers only. Body cells use `vertical-align: baseline` so every cell aligns to the row's first text baseline, including when one cell wraps; never vertically center or bottom-align body rows.
- Give the row-label column enough width for ordinary short labels to stay on one line. Do not wrap a short row label while sibling columns hold unused width. If labels genuinely need multiple lines, wrap at word boundaries and preserve the shared first baseline.
- Do not spend a column repeating the same category for a run of rows. Group related rows with semantic row groups or separate tables when the category changes how the rows are interpreted. Keep the category column only when readers need its value for row-level sorting or filtering.
- Use normal density for ordinary short tables; compact density is for genuinely dense lookup.
- Highlight a recommended row only when the source supports the recommendation.
- Reorder columns around the reader's lookup task before shrinking or wrapping them.
- Give dense evidence enough width before choosing a split layout. A table with five or more columns, or any table whose headers wrap at normal desktop width, normally owns the full section width. Never clip, truncate, or shrink a header to preserve a neighboring prose rail; move the introduction above the table or simplify the columns.

```html
<th scope="col">Product</th>
<th scope="col" class="report-numeric">Overall Score</th>
<!-- ... -->
<th scope="row">Model A</th>
<td class="report-numeric">82</td>
```

Use a qualitative comparison for concise differences; use a comparison table when exact row-by-row scanning matters. Peer columns must have matching type roles and aligned row starts. If one peer needs a different structure, it is not a peer grid.

Diagrams follow the same discipline as charts. Place nodes on shared grid lines with equal gaps, and route connectors horizontally and vertically with right-angle turns, never through a node or a label. Weight encodes importance: the main path is heaviest, and secondary paths are lighter or dashed. Use one arrowhead shape throughout: a solid triangle about 3 times as wide and 4 times as long as its line's stroke, so a heavier line gets a proportionally larger head. End the line at the base of the head so the stroke never shows past or beside the tip, and let the tip touch the edge of its target. Labels sit beside their connector with clear space, never on it. Nodes are plain rectangles; a decision may be a diamond.

#### Calculators and interaction

Treat interaction as evidence, not decoration. A calculator should make one model legible and let the reader test the assumptions that materially change the result.

Define one canonical state model: variables, fixed inputs, formulas, units, full precision, ranges, increments, defaults, display precision, and dependencies. One control owns each variable. Fixed parameters are not controls. Pre-render the default result. Update dependent outputs atomically from full-precision state, then format for display.

Keep the focal result, controls, and supporting outputs in one coherent tool. When using the calculator is the reader's main job, the working tool is the dominant object in the first viewport; do not delay it below oversized orientation copy or a sparse hero. Do not precede it with a ceremonial static version of the same answer or follow it with a default-scenario recap. Explain formulas, assumptions, bounds, or interpretation only when they help the reader trust or use the model.

Build every input from Ozma form components with visible Title Case labels, helpers only when needed, clear units, and one concise live status. Use Text Field for short single-line entries; Dropdown for three or more options; Radio Button for fewer than three or for any single choice; Checkbox for multiple choices; and Toggle only for an instant on and off setting. Mark required fields with an asterisk attached to the label (Email*), and never let placeholder text replace a label or hold critical information. Validate in real time when possible, otherwise on submit. Show an invalid field with a 2px error-red border and, directly below it, red error text that starts with the circled alert icon and gives a specific message that says what to do (Enter a valid email address, not Oops! or That's not a valid email address). Say sorry only when CR's systems caused the error. Report a form-level result in one Inline Alert (Success, Error, or Information) with a headline and one to two lines of body text, and never move focus into it. Keep Ozma's focus indicator as shipped: a 2px brand green (`#00803E`) ring offset about 2px that follows the control's shape (a 2px green border on Text Field and Dropdown, and the button's own color on Buttons). Never remove or restyle it, and make every control reachable and operable with Tab, Enter, and Space; remove disabled controls from the tab order and distinguish them visually. Preserve invalid entries and the last valid result rather than silently clamping or defaulting. Keep all controls and results usable by keyboard and screen reader. Follow each component's documented keys: Accordion and Dropdown use the arrow keys and Home and End, and Esc closes a Dropdown. Tooltips dismiss with Escape and stay open while hovered. Announce loading with `aria-live`, and give icon-only buttons an `aria-label`.

Use a Modal for one task or message: the Standard variant for forms and confirmations, and the Expressive variant (Neutral, Brand, Coral, Kiwi, or Blue) only for promotional or editorial moments, sparingly. Use the 400, 600, or 800px width, keep it centered, and open one at a time. It dismisses by close button, Esc, or overlay; focus moves to its first interactive element, stays trapped inside, and returns to the trigger on close.

Put helper and error text in the Ozma Text Field's supporting text. Ozma has no unit-prefix or unit-suffix field and no textarea, so put units in the label or supporting text until one exists. Formatting rules and character limits are not built into Text Field; add them when the field needs them, and flag the missing component to the Ozma team.

#### Motion and delight

Default to stillness. Never add auto-scrolling marquees, simulated typing cursors, or decorative pulsing status indicators. Add motion only when it explains a state change, preserves continuity, or confirms an action. Never gate reading behind animation, reveal every section on scroll, move imagery on hover, or add bounce, parallax, cinematic transitions, sound, or spectacle. Keep the base experience complete without motion. Avoid auto-play and unexpected animation, and keep any animation subtle, purposeful, and optional. Reduce or remove it under `prefers-reduced-motion`. Give every animation or media item a visible pause, stop, or mute control. A Carousel moves only on arrow or swipe input, one slot per step; never auto-advance it.

For CR pages, create delight through unusually clear evidence or unusually low interaction friction: a comparison understood immediately, a tool that makes a model obvious, or a reader-specific interaction that removes work. The CR voice may be friendly and lighthearted, and a truly celebratory success message, such as a confirmed signature or gift, may use one exclamation point. Never use humor or celebration in an error message, and do not manufacture personality with jokes, Easter eggs, decorative motion, or effects.

#### Media and icons

Use supplied screenshots, diagrams, customer media, or logos only when they are evidence or materially improve understanding. Never add decorative AI illustrations, abstract shapes, fake product screenshots, or mandatory hero media, and use stock imagery only when the CR brand team supplies or approves it. Crop images to Ozma ratios only: 1:1, 16:9 for featured articles, 3:2 for product shots, 2:3, or 9:16. When color sits beside a photo, accent the photo's dominant hue from the secondary palette and avoid a background that is too similar. Show people with the Avatar component, always circular. Use only icons from the Ozma icon library, which derives from Material Design outline icons: 24px square with a 20px live area, a 2px stroke, and 0 or 2px corners. Pair icons with text labels or an `aria-label`, give critical icons 4.5:1 contrast, and use an Icon Button only where space is limited. Do not use icons as decoration, crowd many together, or place them in colored tiles. Request new icons through the Ozma contribution process.

When an artifact needs a visual and none is supplied, show the subject itself from supplied facts: the product as tested, a CR rating shown with Ozma ratings components, a sourced quote, or a diagram of the mechanism drawn as crisp vector shapes. Never invent interface states, ratings, test results, metrics, signature or donation counts, dates, or labels to fill a visual.

### Apply the canvas

Apply only the section that matches the artifact.

#### Documents: reports, proposals, briefs, benchmarks, calculators

A document is read alone and may be audited. It supports the executive path and the audit path, keeps prose near 60–68 characters, lets evidence use the full width, and uses the default light Ozma surfaces. Use the Ozma CSS, its type styles, and its tokens unchanged. A document should not resemble a marketing campaign: no hero, no persuasion beyond the evidence, and no invented call to action.

Every completed document has the same CR authorship outcome. Ozma does not yet publish page shells, templates, or patterns; it says these come at a later stage of maturity. Build the header and footer with semantic HTML, the CR logo, and Ozma tokens, and do not invent Ozma class names. Put the Primary Logo on the left of the header and the monogram on the left of the footer.

The header's right side may contain at most two sourced fields such as the audience, period, purpose, or confidentiality. Write short labels in Title Case and phrases in Sentence case. Do not invent metadata. Align the logo and metadata to the same baseline. Keep the footer quiet: monogram left, at most one sourced ownership or confidentiality line right. Separate both shell regions with spacing, not routine borders.

Keep preparation, audience, and document-state metadata in the masthead. Do not repeat it as a preamble between the masthead and the page-defining title.

Build the shell from semantic HTML in this order, with page-owned class names:

```html
<body>
  <a class="report-skip-link" href="#main">Skip to Content</a>
  <header class="report-header">
    <img class="report-logo" src="[approved CR Primary Logo file]" alt="Consumer Reports">
    <div class="report-meta">...</div>
  </header>
  <main id="main">...</main>
  <footer class="report-footer">
    <img class="report-monogram" src="[approved CR monogram file]" alt="Consumer Reports">
    <span>...</span>
  </footer>
</body>
```

Use the approved logo files as supplied. Do not substitute text, inline art, a redrawn monogram, or a different logo treatment.

#### Marketing and launch pages

A visitor arrives cold and decides within seconds whether this is for them. The page makes what the product does unmistakable, proves it, and makes the next action obvious. It is still CR: built on Ozma neutrals and type, with CR's greens and expressive pairs used deliberately, and exact. Energy comes from scale, proof, and the subject itself, never from adjectives or effects.

- **Opening.** The first viewport holds the page-defining headline, one supporting paragraph, and the primary action, all visible without scrolling at 1440 × 900 and at 375 × 844 (Ozma's large and small comp widths; the heights are CR defaults, since Ozma sets none). A hero visual never takes the height the action needs. The headline says what the product does or what changes for the visitor in about eight words or fewer. Put proof in or directly under the hero: a CR rating shown with Ozma ratings components, a view of the product, or the strongest sourced number.
- **Hero shape.** On desktop, use two columns: the headline in columns 1–7, and the paragraph, actions, and proof in columns 8–12. Use one centered column only for a short headline with nothing to set beside it. Never leave half the first viewport empty beside a left-aligned column.
- **Actions.** Use the Ozma Button: one Primary Button per screen, paired with Secondary and Tertiary Buttons in that order, all in the same size and tone (Brand for CR actions, Neutral, or Destructive). Use Ozma's small, medium, or large size, with medium as the default, and never mix sizes side by side; use a Button Group. Buttons are pill-shaped: Ozma's Button images show fully rounded ends (`radius-full`) in every type, size, and state. Primary is a solid fill, Secondary a transparent fill inside a 1px outline in the button's color, and Tertiary text only with no underline; Secondary and Tertiary gain a light neutral fill on hover. On dark surfaces the Brand Primary is CR Green `#00AE3D` with a black label. Disabled Buttons show a gray fill or a dashed gray outline. Icon Buttons are circles. Use the component as shipped. Write labels in Title Case as a verb and noun, up to three words or about 20 characters, with no punctuation, never wrapped or truncated, such as `Become a Member`; use the labels the brief supplies. Repeat the same pair once in a closing section. On mobile, buttons inside containers span the full width; in a Modal or sheet they stack with the Primary on top. Use Text Links, not buttons, for navigation, and name the destination (`How Testing Works`), never `Learn More` or `Click Here`. Mark external links with the trailing `launch` icon (Ozma's name for the open-in-new glyph) in the link color. [Confirm with the Ozma team: Button heights, which the images suggest are about 32, 40, and 48px.]
- **Chrome.** A header with the CR logo on the left, at most five links, and the primary action on the right. The first link starts outside the logo's clear space, and no product, campaign, or event name is attached to the logo. A quiet footer with the monogram. No document masthead metadata. Ozma publishes no header, navigation, or footer component; build them from Ozma tokens and flag them to the Ozma team. Keep the header near 64px tall until Ozma sets a height.
- **Scale.** Hero headline `sans.display-lg` (64px desktop, 48px mobile), or `sans.display-xl` (80/56) or `sans.display-hero` (120/64) when scale is earned, in Bold at line height 1.1 with each style's tracking. Section headings `sans.heading-xl` (56/40) or `sans.heading-lg` (48/32). Hero paragraph `sans.lead-text-md` (20/18) or `sans.lead-text-lg` (24/20) in `color-foreground-secondary`. Body `sans.body-default` (16px). A lone proof number uses a display style (64, 80, or 120px).
- **Layout.** Cap content with `container-max-width.narrow` (1328px), or `container-max-width.wide` (1756px) for wide layouts, and use the Ozma grid preset for each breakpoint. Section padding `spacing.core.1200` (96px) on desktop and `spacing.core.800` (64px) on mobile. Separate sections with space or one hairline, not alternating background bands. Present peer capabilities as a ruled grid, cells divided by hairlines with no card around each, or as rows, and give the most important capability more width than the rest.
- **Proof.** Show each number with its unit, population, and period on the adjacent line. State each proof point once at full scale; the hero may preview one number that a later section explains rather than repeats. Keep a required caveat beside its claim at readable size, not in a footnote block. Quote customers exactly, with attribution. Show customer logos only when supplied and approved, in monochrome.
- **Allowed here.** The Ozma `sans.eyebrow` style above a section heading only where it adds information the heading lacks, never on every section; an Ozma Divider, a 1px solid line with square ends, usually the Subtle tone (`#D8D9D4`); and layout grid lines drawn as structure behind a hero. Use a Badge only for product status or attributes (CR Recommended, or Primary or Secondary tones), at most two per group, never for editorial or campaign labels. Still rejected: hand-made all-caps tracked labels, decorative gradients, glows, icon tiles, and a card around every feature.
- **Build.** Load the Ozma foundation CSS at the root, omit the document masthead, use the Ozma Button component for actions, and build the header, hero, and sections with a page-owned class prefix and Ozma spacing, radius, and breakpoint tokens at the sizes above. Give every code block `max-width: 100%` and `overflow-x: auto`. The page uses Ozma's default light surfaces and inverse tones, and must hold in both.

#### Advocacy and donation pages

Ozma names member advocacy and donor solicitation as content types led by the caring voice, and it allows “please” when CR asks for a donation, but it has no advocacy or donation components or patterns. These are CR rules outside Ozma, built from Ozma components and tokens. [Confirm with the Advocacy, Fundraising, and Ozma teams.]

- **Opening.** The first viewport states the issue or need in plain words, what the reader's action or gift will do, the action itself, and one piece of sourced evidence, such as a CR test result or investigation finding.
- **Voice.** Lead with caring: respectful, sympathetic, and approachable. Inform without provoking. Say “please” when asking for a donation. Never invent urgency, deadlines, decision-makers, goals, matching gifts, or totals; state them only when the source supplies them.
- **Petition and action forms.** Build them from Text Field, Checkbox for opt-ins, one Primary Button with a specific Title Case label, and one Inline Alert for success or error. Ozma has no textarea, stepper, or form error summary; flag each one you need to the Ozma team.
- **Donation amounts.** Offer preset amounts and the one-time or monthly choice as Radio Button groups, Ozma's only single-select control; Selectable Chips are multi-select. Ozma's Text Field has no currency prefix, so name the currency in the label (Other Amount in Dollars) until an amount field exists.
- **Progress.** Show signatures or dollars raised as aligned text (12,480 of 15,000 signatures) or as a neutral or brand-colored bar built from Ozma tokens. Never reuse the Ratings Bar or ratings colors for progress.
- **Disclosures.** Keep tax-deductibility, recurring-billing, and privacy text beside the action at readable size, never in a footnote or tooltip, and use the exact text the Fundraising team supplies.
- **Confirmation.** Confirm a signature or gift with a Success Inline Alert or a confirmation page that says what happens next. One exclamation point is allowed, because a completed action is a true celebration.
- **Accessibility.** Meet WCAG 2.2 AA, including Redundant Entry, Accessible Authentication, and Focus Not Obscured: a sticky action bar must never cover the focused field. Use `autocomplete` on name, email, and address fields, and never time out a form without warning.

#### Slide decks

A deck supports a speaker. Each slide is seen for seconds, from a distance, while someone is talking. Design for the back of the room: fewer words, larger type, one point at a time. Anything the audience must study belongs in an appendix or a document, not on a slide. Ozma documents no slides or decks; the rules below are CR rules outside Ozma, built on Ozma tokens and the CR logo rules.

- **Canvas.** 16:9. Design at 1920 × 1080 and keep every slide the same size. Keep a margin of at least 96px on every side, and one set of margins and column lines across the whole deck so titles, content, and footers never shift between slides.
- **Arc.** Setup, evidence, synthesis, then a close on the decision, next step, or question. Plan about 8 to 12 slides for a 15-minute talk and 6 to 10 for an executive decision. When the room must decide, state the conclusion first and give the ask its own slide at statement scale. Exact tables and method notes go in an appendix after the closing slide.
- **One point per slide.** The headline states the point as a sentence the speaker could say aloud, in Sentence case (Ozma's rule for complete sentences), on at most two lines. The rest of the slide is the evidence for that sentence, never a restatement of it. If a slide needs more than about four short items or 40 words, split it. No paragraphs, and no speaker script on slides; put the script in presenter notes when the format has them.
- **Whole frame.** A slide is a fixed frame, not a page: size the content to the frame instead of letting it take its natural height. Build every slide as three rows: the headline on the top margin, a body that takes all the remaining height, and the footer on the bottom margin. The evidence spans at least two thirds of the body's height. Get there by scale, never by adding content: draw a chart, timeline, or diagram to the full height and width of the body, with its bars, rows, and labels sized up to match; let the rows of a table or comparison share the body's height; set a number, a short list, or a row of peers at the top of its size range. The sizes below are ranges, and the floor is for a full slide: when the body has room, use the top of the range. Evidence that covers less than half the body, whether it sits under the headline or floats in the middle with empty bands above and below, is too small. Make it larger, or drop the headline and set the point as a statement slide. If content does not fit at the floor sizes, split the slide.
- **Slide kinds.** Vary the kind with the content while holding the grid: title, statement, single number, evidence, comparison, quote, code, section break, closing. Do not make every slide a headline over a row of boxes.
- **Scale at 1920 × 1080.** Slide headlines 64 to 72px. A statement slide 96 to 112px. A single hero number 200 to 250px. Body and list text 32 to 40px. Chart labels, axis ticks, captions, table text, and supporting labels 28px or larger; split an appendix table across slides rather than shrinking it. Code is set in the system monospace stack at 28px or larger: show only the lines that matter, and put before and after on separate slides when both will not fit at that size. Footer, slide number, and source lines 20 to 24px, and nothing smaller appears on a slide. Headlines use Semibold, the Ozma heading weight, with the tracking of the nearest Ozma heading or display style; text above 96px and large numerals use Bold with display tracking (-1px to -1.5px). Scale every size with the canvas on other dimensions.
- **Authorship.** The title slide carries the CR Primary Logo. Every other slide carries one monogram, at least 24px tall, alone in the same corner of a quiet footer; the deck title and slide number, if shown, sit together in the opposite corner. Never show two marks on one slide, and never repeat a document masthead.
- **Theme.** Use `color-background-inverse-primary` (#050500) with `color-foreground-inverse-primary` (#FFFFFF) type for a stage, a dim room, or a keynote, and `color-background-primary` (#FFFFFF) with `color-foreground-primary` (#050500) type for a bright room, a shared screen, or a deck that will be read or printed. When the setting is unknown, use the inverse surface. One slide in CR Green or an Expressive Theme pair may mark a deliberate turn such as a section break or the ask. Build CR decks on Ozma neutrals and add an accent only when it carries meaning.
- **Evidence.** One chart or comparison per slide, with about six marks at most, direct labels, and the unit and basis in one caption line. Simplify the chart for the room and keep exact values in the appendix. Keep the caveat that changes interpretation on the same slide as its claim.
- **Build.** For an HTML deck, load the Ozma foundation CSS at the root, set the deck's surface with the primary or inverse background tokens rather than `data-theme`, and build each slide as a page-owned fixed frame at the sizes above. Slides are still; reveal in steps only to pace an argument.

#### Fixed graphics: social cards, link previews, title cards

A graphic is glimpsed small, in a feed, beside competing content. It carries one statement and the CR logo. Remove everything else. Ozma has no social card or link preview guidance, so these are CR rules outside Ozma, apart from the logo rules; Ozma recommends the Monogram With Circle Background for social media.

- **One message.** One headline, or one number with its label, or one quote with its attribution. If a second idea is needed, make a second graphic. Use only supplied facts; never add a command, date, label, or product detail the source does not contain.
- **Canvas.** Use the exact pixel size requested; a link preview is 1200 × 630. Keep a margin of about 5% of the width, 60 to 64px at 1200, and keep all content inside it.
- **Scale at 1200px wide.** Headline 64 to 96px: use the largest size at which it fits inside the margins in three lines or fewer, at line-height 0.95 to 1.05 and -0.06em tracking, in Semibold, or Bold when it must read at thumbnail size. Balance the lines and never leave one word alone on the last line. Secondary line 28 to 40px. Nothing below 24px. A lone number may fill up to half the height, at -0.02em tracking. Scale every size with the canvas width, and check at one third size that the message reads and its word spaces stay open.
- **Mark.** The CR Primary Logo sits top-left on the margin, at least 40px tall. [Confirm with CR Brand: logo size on social graphics, as a share of canvas width.] Use the monogram, or the Monogram With Circle Background on a busy or photographic surface, only on a graphic too small to hold the logo, and never below 24px. Nothing sits beside it: name the product or campaign in the message, not next to the logo.
- **Surface.** One solid background from Ozma: `color-background-primary` (#FFFFFF), `color-background-secondary` (#FAFAF7), `color-background-inverse-secondary` (#191A16), or `color-background-inverse-primary` (#050500), or one Expressive Theme pair used tone on tone, with type in the matching foreground token. Use photography only when it is supplied and approved, with a background accenting its dominant hue. No gradient, glow, texture, invented interface, or decorative grid.
- **Composition.** Left-align. The mark anchors the top margin and the message anchors the bottom margin or sits directly beneath the mark. The message is the only content, so let it span most of the width; if it uses less than half the canvas, the type is too small. On a square or tall canvas, size the message to fill the height below the mark instead of leaving an empty band between them.
- **Sets.** Graphics made together share one background, one margin ratio, one mark position and relative size, and the same type roles, even when their dimensions differ.
- **Build.** For HTML that will be captured as an image, load the Ozma foundation CSS at the root, fix the surface with background tokens, and build each graphic as a page-owned fixed frame at its exact pixel size.

#### Email

An email is opened in an inbox, often on a phone, often with images blocked. Ozma has no email components, templates, or accessibility rules; it names email only for the Monogram With Circle Background. These are CR rules outside Ozma. [Confirm with CR Brand and the email team.]

- **Layout.** One column about 600px wide that reflows on a phone. Live text, never text baked into images.
- **Type.** CR Averta where the email client supports it, with a system sans-serif fallback, and body text at 16px or larger.
- **Mark.** The CR logo, or the Monogram With Circle Background, as an image with `alt="Consumer Reports"`.
- **Voice.** Use the lead tone the content calls for: caring for donor solicitation and member advocacy, friendly for sign-ups and upsells, and informative for confirmations.
- **Action.** One primary action, built as live text on a colored cell so it shows with images off, labeled in Title Case as a verb and noun.
- **Color.** Ozma neutrals and the CR greens, checked in light and dark email clients, which may invert colors.
- **Access.** Give every image alt text, set the language, use real headings, mark layout tables `role="presentation"`, and make the message readable with images off.

### Inspect and revise privately

Render the actual result when tooling exists, at the size it ships at: pages at the Ozma comp widths (375, 1024, 1440, and 1900px) and at the 320px minimum, in the surface tones they ship with, every slide at its fixed canvas, and every graphic at its pixel size and again at one third scale. Inspect the first viewport, the full page, and every inverse or expressive surface. Also verify responsive reflow before handoff, but do not expose an evaluation matrix or critique report unless the user asks for one.

Review in this order:

1. **First read:** Is CR authorship immediate? If the reader saw only the first viewport, would they remember the central relationship, decision, or tool rather than only the title or mood?
2. **Canvas fit:** Would a deck read from the back of a room, with one point per slide and nothing below the size floor? On every slide, does the evidence span at least two thirds of the height between the headline and the footer, and is anything still at its minimum size while the slide has room? Does a marketing, advocacy, or donation page show its headline, action, and proof in the first viewport? Does a graphic carry one statement that survives at one third size? Did the chrome, density, or type scale of another canvas leak in?
3. **Language:** Can the least specialized named stakeholder explain the answer after reading the headings and captions? Does the copy read at about a seventh to eighth grade level, in the lead tone its content type calls for, with CR capitalization and punctuation? Is every unfamiliar term defined in plain words? Did simplification preserve every material qualifier and avoid broader claims than the source supports? Does the methodology describe the chosen method and its limits rather than an execution diary?
4. **Composition:** Is there one dominant object? Does each section advance the argument? Is any empty space accidental?
5. **Typography:** Are roles consistent, peer values equal, baselines aligned, prose readable, gutters unmistakable, and vertical rhythm relational rather than uniform? Does each visible gap have one owner? Can you name the relationship behind every vertical distance, and is every heading closer to its own content than to the block above it?
6. **Evidence:** Does geometry prove the claim? Are chart marks square, is every annotation centered on its mark, does every arrow sit centered between what it joins, and do all arrowheads match? Do repeated rows share exact label, plot, value, and annotation grid lines? Are tables full width? Do headers match the alignment of representative cells in every column? Does a short row label wrap while another column has room? Does a repeated category waste a column? Is any default audit subset neutral and declared? Are chart labels clear? Is anything repeated without a new reader task?
7. **Restraint:** Can any surface, border, pill, icon, label, color, paragraph, or section be removed without losing meaning, affordance, or rhythm? If yes, remove it.
8. **Contrast and reflow:** Does every text, icon, and control meet 4.5:1 in every state, and do badges, chips, and rating scores have 3:1 to their background? Are inverse tones used on dark surfaces? Does the page recompose without overflow or character-level wrapping? At 320px and 375px wide, is any table, command, or code block cut off instead of scrolling inside its own box?
9. **Trust and access:** Are semantics, focus, labels, text alternatives, sources, caveats, and interaction behavior sound? Run ARC Toolkit, Lighthouse, or Pa11y, plus eslint-plugin-jsx-a11y in code, then test manually with a keyboard and a screen reader. Does focus follow visual order and stay unobscured? Is every target at least 44×44px? Is reduced motion honored? Are alt text and labels specific, and does nothing rely on color alone?

Fix the highest-impact systemic defect, render again, and repeat until no known material visual or usability issue remains. Keep this work internal. Deliver the requested implementation, not a score, process diary, comparison log, or self-critique.

## Reject generated-design reflexes

Do not ship any of these recognizable defaults:

- All-caps or tracked labels other than the Ozma `sans.eyebrow` style, kickers, overlines, and decorative numbered section labels.
- Decorative gradients, glows, blobs, stripes, textures, glass, or ornamental shadows.
- Generic centered hero copy followed by a card grid.
- Repeated metric boxes when one composed relationship would be clearer.
- A Badge, pill, or rounded capsule for ordinary metadata, chart annotations, or editorial labels; a single Chip (chips come in groups of two or more); a Chat Chip used for anything but an Ask CR entry point; or the Ratings Overall Score label variant used for anything but a rating.
- Cards nested inside cards, or borders used to repair weak hierarchy.
- A dark rounded rectangle around every chart or calculator.
- Icons from outside the Ozma icon library, icon tiles, oversized or mixed-style icons, or an icon-only button where a labeled Button fits.
- Tiny muted prose, arbitrary font sizes, inconsistent peer values, or misaligned baselines.
- A narrow table floating inside a wide section, or a wide table compressed into broken words.
- Decorative charts, redundant visualizations, legends that replace direct labels, or color without meaning.
- Repeated full-width bars that do not share a scale or encode a visible difference.
- Identical section silhouettes across unrelated reader questions.
- Repeated recommendation, summary, rationale, and conclusion sections that say the same thing.
- Authoring-process narration such as how the page was organized, why a representation was chosen, or how source fields were renamed. Keep concise interpretive captions that state an evidence-led takeaway or limitation.
- Directional references such as “shown below” or “see above.”
- Visible theme controls, an invented dark mode, print-only UI, unapproved stock imagery, fake screenshots, or decorative brand marks.
- “Consumer Reports” or “CR” typed beside a drawn monogram in place of the real logo, or a ® the brand team does not require.
- A product, team, or event name set beside the mark as an improvised lockup.
- Rounded bars, columns, tracks, or legend swatches in a non-rating chart; hand-drawn rating bars or circles, recolored ratings, or a score moved away from the right of its bar.
- Arrowheads that differ in size or shape, sit off their line, or let the stroke show past the tip.
- More than one Primary Button on a screen, stacked Inline Alerts, nested Accordions or Tabs, a Dropdown with fewer than three options, links or buttons inside a Tooltip, a Modal moved off center, or a Carousel without peek.
- Invented commands, interface states, dates, labels, or metrics added to fill a visual.
- Invented urgency, deadlines, matching gifts, goals, or signature and donation counts in an advocacy or fundraising ask.
- Hype words, rhetorical questions, rebuttal cadence, “Oops!” errors, Learn More and Click Here links, ellipses, and exclamation points outside true celebrations.
- A report cut into slides: small type, paragraphs, a masthead on every frame, or a table the room cannot read.
- A slide whose content is small and floats in the frame, with empty bands above and below it or an empty lower half.
- A headline over a row of equal boxes, repeated slide after slide or section after section.
- A marketing page that reads as a memo, or a document that reads as a campaign.

When you catch one of these, rewrite the element so it is no longer needed; do not shrink, mute, or restyle it.

Do not compensate for avoiding these defaults by producing a sterile anti-design template. CR restraint is precise hierarchy, excellent typography, clear evidence, strong alignment, and deliberate tension, with CR's greens and expressive colors used where they carry the brand. It is not merely black, white, thin rules, and large empty margins.

## Foundation values

In code, use the CSS custom properties from `foundation.css`, named in Use Ozma tokens and components. Use these raw values only when the CSS cannot load, such as in a Figma frame, a slide, or an image. They match the Ozma 4.2.0 tokens; never mix them with another palette or scale.

- **Type families.** CR Averta (`sans`: Averta W01 Regular, Semibold, and Bold) for everything except editorial headlines and code. Publico Text (`serif`, `serif-semibold`) for editorial headlines. Both are licensed and ship with the Ozma package, not Google Fonts. Fall back to the system sans-serif and serif. Ozma names no monospace; use the system monospace stack for code and identifiers.
- **Weights.** Regular 400 for body and lead text, Semibold 600 for headings, subheadings, the eyebrow, and strong body, Bold 700 for display only.
- **Heading scale, desktop size over line height, with tracking.** Display 120/1.1 (-1.5px), 80/1.1 (-1px), 64/1.1 (-0.5px). Headings 56/1.1 and 48/1.1 (-0.5px), 40/1.1 (-0.2px), 32/1.2 and 28/1.2 (-0.2px). Subheadings 24/1.2, 20/1.2, and 18/1.2 (-0.2px). Mobile sizes: 64, 56, 48, 40, 32, 28, 26, 24, 22, 20, and 18. Serif headings use line height 1.2 and 0 tracking.
- **Text scale.** Lead 24/1.4 and 20/1.4, body 16/1.5, compact 16/1.4, small 14/1.4, extra-small 12/1.4. Eyebrow 14/1.4, Semibold, uppercase, +2px tracking. Ozma has no 13px size.
- **Light theme.** Background `#FFFFFF` (`color-background-primary`), secondary background `#FAFAF7`, tertiary background `#F2F2ED`, primary text `#050500`, secondary text `#666661`, hairline `#D8D9D4` (`color-border-subtle`), strong border `#666661`.
- **Inverse surfaces.** Ozma has no dark theme. Its inverse tokens are background `#050500`, `#191A16`, or `#262622`, primary text `#FFFFFF`, secondary text `#D8D9D4`, and hairline `#3F403D` (`color-border-inverse-subtle`).
- **Contrast surface.** `color-background-inverse-secondary` `#191A16` with text `#FFFFFF` and secondary text `#D8D9D4`.
- **Spacing.** A 4px base, `spacing.core.*`: 2, 4, 8, 12, 16, 20, 24, 28, 32, 40, 48, 56, 64, 72, 80, 88, and 96. Sizing tokens continue to 104, 112, and 120.
- **Shape.** Radius 4, 8, 16, 24, 32, and 56 (full). Images use 8, 16, or 24 by size. Borders are 1px (thin) or 2px (thick). Ozma's component images show these shapes: Buttons, Chips, Toggles, and segmented Tabs are pills (`radius-full`); Icon Buttons, Radio Buttons, Avatars, and the Ratings Overall Score are circles; the Ratings Bar is a pill track; Text Field, Dropdown, Checkbox, and Badge use about 4px; Inline Alert, Modal, Tooltip, and Carousel slots use about 8px; a Chat Chip is a speech bubble with a square bottom-right corner. A card that insets an image is one radius step larger than the image. [Confirm with the Ozma team: the 4px and 8px values are estimated from the images.]
- **Brand.** CR Green `#00AE3D` (`color-background-inverse-brand`) on dark backgrounds or with dark text. `color-background-brand` (green-400, `#00803E`; Ozma's Color Tokens page mistypes it as `#0803E`, and its Button images use `#00803E`) on light backgrounds with white text. Brand muted background green-100 `#DAEDE0`.
- **Ratings.** Excellent `#00AE3D`, Very Good `#BFD730`, Good `#FFD500`, Fair `#FFA500`, Poor `#FF2B33`, for ratings components only.
- **Shadow.** `shadow.subtle`, `shadow.strong`, and `shadow.prominent`, for real elevation in light mode only.
- **State.** Hover is a black overlay at 8% or 16%, press at 16% or 24%; inverse hover and press use white at 16% and 24%. Scrims are black at 30% or 60%.
- **Grid.** 4, 8, and 12 columns at 320, 768, and 1200px, as set in Grid and alignment.
- **Marks.** Use the official CR logo files in the variant that matches the background.

## Use Ozma tokens and components

Ozma's CSS is the published API. Use its exact custom properties and class names; there is no single bundled class layer.

**Tokens.** Never invent, alias, or redeclare an Ozma variable, and never write raw colors, spacing, or radii when a token exists.

- Color: `--ozma-{foreground|background|border}-color-{foreground|background|border}-{role}`. Roles include `primary`, `secondary`, `tertiary`, `brand`, `brand-muted`, `disabled`, `attention` (errors, `#AE0D00`), `attention-muted`, `caution`, `information`, and `inverse-*` for dark surfaces; borders add `strong`, `subtle`, and `black`. Example: `var(--ozma-foreground-color-foreground-primary)`.
- Spacing and sizing: `--spacing-core-{0|25|50|75|100|200|250|300|350|400|500|600|700|800|900|1000|1100|1200}` (0 to 96px on a 4px base; 100 is 12px, 200 is 16px, 300 is 24px) and `--sizing-*` on the same scale to 120px.
- Shape: `--ozma-shape-radius-{none|xsmall|small|medium|large|x-large|full}` (0, 4, 8, 16, 24, 32, 56px) and `--shape-border-{thin|thick}` (1px, 2px).
- Elevation and state: `--ozma-shadow-{subtle|strong|prominent}`, `--ozma-state-layer-color-state-layer-{hover|hover2|press|press2}`, and `--ozma-scrim-color-scrim-{background|backgrounddark}`.
- Ratings: `--ozma-ratings-color-ratings-{excellent|very-good|good|fair|poor}`, in ratings components only. Expressive pairs: `--ozma-expressivetheme-expressivetheme-{color}-{light|onlight|dark|ondark}`, only as documented pairs.
- Layout: `--container-max-width-{narrow|wide}` (1328, 1756px). Variables do not work inside `@media`; write 768px, 1200px, and 1900px there, mobile first.

**Type.** The CDN ships the type tokens but not the typography classes. Build each style the page uses from its tokens, mobile first, switching to desktop at 768px, and never set family, size, or weight by hand:

```css
.cr-heading-lg {
  font-family: var(--ozma-text-style-sans-mobile-heading-lg-font-family);
  font-size: var(--ozma-text-style-sans-mobile-heading-lg-font-size);
  line-height: var(--ozma-text-style-sans-mobile-heading-lg-line-height);
  letter-spacing: var(--ozma-text-style-sans-mobile-heading-lg-letter-spacing);
  font-weight: var(--ozma-font-weight-semibold);
}
@media (min-width: 768px) { .cr-heading-lg { /* same four tokens without "mobile-" */ } }
```

Styles: `display-{hero|xl|lg}` (Bold), `heading-{xl|lg|md|sm|xs}` (`xl` Bold, others Semibold), `subheading-{lg|md|sm}` (Semibold), `lead-text-{lg|md}`, `body-{default|compact|sm|xs}`, each body style with a `-strong` (Semibold) form, `eyebrow`, and `pull-quote`. Serif styles use `--ozma-text-style-serif-*` where defined. Sans `heading-xs` is 16px on mobile, the same as body text, so use `heading-sm` for section titles that must stand out on a phone.

**Components.** Copy canonical markup and change only content, IDs, URLs, and documented modifiers. Classes follow `ozma__{block}-{element}--{modifier}`; Text Link alone uses one underscore (`ozma_text-link`). Every label sits in its text span. The roots and modifiers are:

- **Button.** `<button class="ozma__button ozma__button--primary ozma__button--medium ozma__button--brand" type="button"><span class="ozma__button-text">Become a Member</span></button>`. Types `--primary|--secondary|--tertiary`, sizes `--small|--medium|--large`, tones `--brand|--neutral|--destructive` and their `--inverse-*` forms, `--full-width`. Use the same classes on `<a>` for a link styled as a button. Button Group wraps buttons in `ozma__button-group ozma__button-group--horizontal` with `role="group"` and an `aria-label`.
- **Icon Button.** `ozma__icon-button` with the same type, size, and tone modifiers and an `aria-label` that names the action.
- **Text Link.** `<a class="ozma_text-link ozma_text-link--medium ozma_text-link--strong ozma_text-link--as-link ozma_text-link-underline" href="…"><span class="ozma_text-link-text">How We Test</span></a>`. Tones `--strong|--subtle|--brand` and `--inverse-*`; `ozma_text-link-nounderline` only in footers and breadcrumbs.
- **Icon.** `<span class="ozma-icon ozma-icon-{name}" aria-hidden="true" style="--icon-color: currentColor; --icon-size: var(--ozma-font-size-200);"></span>`, using only Ozma icon names such as `check_circle`, `error`, `info`, `close`, `chevron_down`, `lock`, and `launch` (external link).
- **Text Field.** `ozma__textfield` > `ozma__textfield-field` (`role="group"`) > `label.ozma__textfield-label` with `ozma__textfield-label-text`, then `input.ozma__textfield-input`; support text in `p.ozma__textfield-support-content`. Error: `ozma__textfield--error`, `ozma__textfield-label--error`, `ozma__textfield-support-content--error`, and `aria-invalid="true"`. The floating label needs script to add `ozma__textfield--floating`.
- **Radio Button and Checkbox.** Inside a `fieldset` and `legend`: `ozma__radio ozma__radio--medium` > `label.ozma__radio-item` > `input.ozma__radio-control` + `span.ozma__radio-label-text`. Checkbox mirrors it with `ozma__checkbox*` and keeps both inline SVG marks in `ozma__checkbox-icon`. Errors add `--error` and an `-error-text` paragraph after the group.
- **Dropdown, Tabs, Modal, Tooltip, Toggle, Carousel, and selectable or dismissible Chips** need script that toggles their documented state classes and ARIA (`ozma__dropdown-list--opened`, `is-selected`, `is-open`, `aria-expanded`, `aria-selected`, `aria-pressed`). Ozma's Svelte bundles cannot run from the CDN, so write small vanilla JavaScript or prefer a native control. Modal is a `<dialog class="ozma__modal ozma__modal--standard ozma__modal--medium ozma__modal--with-overlay">`, opened by script, never with an `open` attribute in HTML.
- **Inline Alert.** `ozma__inline-alert ozma__inline-alert--{success|error|information}` with `ozma__inline-alert-icon`, `-content`, `-title`, and `-message`; `role="status"` for success and `role="alert"` for errors.
- **Ratings.** Overall score: `ozma__ratings-overall-score ozma__ratings-overall-score--score ozma__ratings-overall-score--large ozma__ratings-overall-score--excellent` holding `ozma__ratings-overall-score__text--score-large`, inside a focusable `role="img"` wrapper with an `aria-label`. Bar: `ozma__ratings-bar` with `__label-text`, `__track`, `__fill--{band}` (`--open-end` below the maximum, width as a percentage), and `__value-score`; `ozma__ratings-bar--locked` for locked scores.
- **Others.** Accordion (`ozma__accordion` on native `<details>`), Avatar, Badge (`ozma__badge--recommended` is fixed), Breadcrumbs (`nav.ozma__breadcrumbs` with an `ol`), Chip and Chat Chip, Divider (`ozma__divider ozma__divider--{tone} ozma__divider--horizontal`, never `<hr>`), and Image (`ozma__image-wrapper` with `--current-radius`) follow the same pattern. Read their markup from the kit's recipes or Storybook before using them; never guess a class.

**Guardrails.** Never write CSS that targets a class beginning with `ozma`, and never restyle a component's borders, colors, type, spacing, radii, or states. Ozma's component CSS sits in `@layer components`, so any unlayered page rule that reaches into a component, such as `.my-form label`, overrides every Ozma state; keep page selectors on page-owned wrappers with a page prefix. Never remove or obscure Ozma's focus styles.

**Gaps.** Ozma has no textarea, date picker, stepper or progress bar, pagination, header or footer, card, table, toast, file upload, or spinner. Compose these from semantic HTML, genuine Ozma pieces, and tokens, mark each one in the HTML with `<!-- DS-GAP: {name}, composed from tokens -->`, and list every gap in the final report for the user to raise with the Ozma team: the team's Slack channel, the Ozma bug board for defects, or the Ozma intake form for new work.
- Ozma's images show visual rules its text omits. Use the components as shipped, and when the CSS cannot load (a Figma frame, a slide, or an image), match these:
  - **Checked and on states.** A checked Checkbox, a selected Radio Button (a thick green ring around a white dot), and an on Toggle fill with `color-background-brand` (`#00803E`) and a white mark. The inverse Toggle uses `#00AE3D`. Disabled controls use a dashed border.
  - **Text Field and Dropdown.** An outlined box with a floating label in a notch of the top border: 1px `#666661`, 2px green on focus, 2px error red on error, a light gray fill on hover. An open Dropdown marks the selected option in bold with a black check mark, not in color.
  - **Error color.** Form errors and the Error Inline Alert use `--ozma-foreground-color-foreground-attention` (`#AE0D00`), never the ratings red `#FF2B33`.
  - **Inline Alert.** A white box with a 1px border on all sides in the variant color, with no side bar, tinted fill, or shadow. Success is `#00803E`, Error is the dark red, and Information is `#666661` with a `#050500` headline. Only the icon, border, and headline take the color; the body stays `#050500`.
  - **Modal.** A flat black scrim at about 60%, a drop shadow, a bare black close X at the top right, and left-aligned title, body, and buttons with Secondary before Primary and no footer bar.
  - **Tooltip.** A `#050500` box (white on dark surfaces) with a sharp arrow pointing at the trigger and a subtle shadow.
  - **Accordion.** A right-aligned chevron that points down and turns up when open, never plus or minus, with 1px `#D8D9D4` dividers.
  - **Tabs.** Underline Tabs mark the selected tab with a full-width `#050500` bar about 4px thick on a 1px `#D8D9D4` divider; the selected label changes color, not weight. Segmented Tabs fill the selected pill with `#050500` and white text.
  - **Chips and Badges.** A selected Chip keeps its white fill and gains a 2px `#050500` border; unselected Chips have a 1px `#D8D9D4` border. CR Recommended is a `#00803E` Badge with white bold capitals. A Chat Chip is pale brand green with no border or icon.
  - **Carousel.** No pagination dots: only circular 1px outline arrow Icon Buttons, dashed when disabled, never filled or recolored.
  - **Avatar and Image.** Avatars are circles with a faint 1px ring, for people only. Empty image placeholders are `#F2F2ED` with a `#D8D9D4` icon.
  - **Breadcrumbs.** Below the header and above the title: non-underlined Strong links separated by a spaced `/`, with the current page in gray and not a link.

## Accessibility and responsive behavior

Use landmarks, one descriptive `h1`, ordered headings, a skip link, native controls, semantic tables, figures and captions, accessible names, visible focus, and text alternatives. Use semantic HTML first and ARIA sparingly and intentionally. Never use a `div` or `span` as a control. Associate every input with a `<label>` or `aria-labelledby`. Write link and button labels that state intent (View Product Test Results, not Learn More). Meet WCAG 2.2 Level AA. Ozma's global requirements cannot be overridden: everything interactive works by keyboard, focus is visible and never obscured, text and UI components meet contrast, color is never the only cue, motion respects reduced-motion preferences, targets meet minimum size, every drag has a non-drag alternative, and media has captions or transcripts, alt text, and accessible controls. Treat source order as reading order.

Do not conceal page overflow. Give grid and flex children `min-width: 0`; reflow before shrinking. Preserve readable type and control sizes. Switch type between the published Desktop and Mobile modes; never resize or detach a style by hand. Make every interactive target at least 44×44px regardless of its visual size, including badges that open tooltips, chips, info icons, links, and close buttons, with enough space between targets to prevent accidental taps. Horizontally scrolling tabs must scroll without selecting. Short comparisons may stack; long ledgers may scroll locally when reordering and simplification cannot preserve lookup. The page must remain usable at every Ozma breakpoint, from 320px to 1900px and wider, and every component must keep contrast in the tone (default or inverse) its surface requires. On a narrow screen a table, code block, or command scrolls inside its own container with its content intact; the page or a parent never clips it. Slides and graphics keep real text in reading order, sufficient contrast for their fixed theme, and a text alternative for every chart. Write alt text for every informative image in 100–125 characters, without “image of,” ending with a period; give charts and diagrams a description on the page too; use `alt=""` for decorative images; and give avatars alt text. Every drag or swipe interaction has a non-drag alternative, and nothing relies on hover or pointer alone.

The target is Consumer Reports judgment, not Consumer Reports decoration.
