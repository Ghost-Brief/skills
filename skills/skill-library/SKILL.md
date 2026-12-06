---
name: skill-library
description: "Shows everyone on a team which AI skills exist, what each one does, when to use it, and when it was last updated. Use whenever someone says \"skill library\" or \"/skill-library\", asks what skills exist or which skill fits a task, asks whether there's a skill for something, or describes a task a listed skill already covers without naming it."
---

# Skill Library

A skill nobody knows about doesn't get used. This skill lets anyone on the
team ask what's available and get an answer in plain language, laid out as
a set of cards they can scan in a few seconds.

It works in any AI tool that can read a file you give it: Claude, ChatGPT,
Gemini, Copilot or anything similar. The registry file is the source of
truth, so the library looks the same whichever tool someone uses.

## What you read

Read `skills-registry.yaml` every time this skill runs. Don't answer from
memory of an earlier read, because the registry changes as skills are added
and updated.

The registry has two parts:

- `library`: the team's name, who owns the library, and where to request a
  new skill.
- `skills`: one entry per skill, with the fields the cards display.

If the registry isn't available in this session, say so in one sentence.
Then list whatever skills you can see loaded in the current session, and
say the list may be incomplete and won't show last-updated dates.

## Default answer: the card library

When someone asks to see the library, show every active and beta skill as a
set of cards. Build it as a rendered visual if this tool can display one
(an artifact, canvas, widget or HTML preview). If it can't, use the text
format further down. Never paste raw YAML, file paths or frontmatter into
the answer.

### Library header

One line above the cards:

- the library name from `library.name` (default: "Skill library")
- the number of skills shown
- the date of the most recent `last_updated` across all skills
- how many skills are new or updated in the last 30 days, if any

### Filters

A row of filter buttons above the cards, each with a count:

- **All**, selected by default
- **New & updated**, for skills added or updated in the last 30 days
- one button per team that appears in the registry's `teams` fields

Filters switch the view in place. Always open on **All**, even if you think
you know the person's team, because a wrong guess hides what they came for.

### Sort order

Most recently updated first, so new work shows up at the top.
Skills marked `always_applies: true` are pinned first, before the rest.

### Each card, in this order

1. **Name.** `display_name` as the card title, written as a heading.
   Under it, in small type, how to call the skill (the `name` field), so
   people can type it.
2. **What it does.** The `purpose` field, one or two plain sentences.
3. **Use it when.** The `use_when` field, one line.
4. **Teams.** One small tag per entry in `teams`.
5. **Last updated.** The date plus a relative time, with the version if
   known ("v12 · Dec 4, 2026 · 2 days ago"). Get it from the best source
   available, in this order:
   1. The AI tool's own version history for the skill, if this session
      can see it (some tools record a version number and publish date
      for each skill).
   2. The `last_updated` and `version` fields in the registry.
   3. If neither exists, show "Last updated: not recorded" and never
      guess a date.
6. **Owner.** "Questions or fixes: {owner}". Leave this line off if
   `owner` is blank.

Badges, shown next to the name, at most one per card. When more than one
applies, use the first match in this order:

1. **New** if `added` is within the last 30 days.
2. **Beta** if `status` is `beta`.
3. **Updated** if the skill was last updated within the last 30 days.

If `applies_to` is set (a brand, product, client or region), add it to the
tag row and say plainly that the skill only covers that scope. Someone who
used one product's skill may assume it works for another.

If a field is missing, leave that line off the card, except for the
last-updated line, which follows the rule above.

Don't show `deprecated` skills unless someone asks for them by name or asks
what was retired.

### Card style

Keep the look simple, clean and brand-neutral, so it fits any company. Use
these defaults unless the team's own design system says otherwise.

- **Layout.** A responsive grid of cards, about 300px minimum per column,
  with 16px gaps. Never let columns squeeze below that. One column on
  phones.
- **Backing.** Each card sits on a soft warm-gray panel (`#f6f5f4`, 12px
  radius, 12px padding), with the card itself on top in white (`#ffffff`,
  12px radius, 1px hairline border in `rgba(0,0,0,0.1)`, 16px 18px
  padding). No drop shadows, gradients or heavy borders.
- **Type.** A clean sans-serif (Inter, or the system font). Only two
  weights, regular and medium. Sentence case everywhere, never all caps.
  - Card title: 16px, medium, near-black (`#1a1a1a`).
  - Call name: 12px monospace, muted gray (`#757575`), directly under the
    title.
  - What it does: 14px, regular, near-black, line height 1.5.
  - Use it when: 13px, regular, secondary gray (`#5f5e5a`), starting with
    "Use it when:".
  - Footer: 12px, muted gray.
- **Team tags.** Small pastel pills (999px radius, 2px 10px padding, 12px
  text). Give each team its own soft tint and use the darkest shade of
  that same color for the text. Good tints: lavender `#eadbfa`, mint
  `#ddfcfa`, peach `#ffe9d3`, pale blue `#e6f3fe`, pale yellow `#fdf1cf`.
  The same team always gets the same color across every card.
- **Badge.** One small pill at the right of the title row, in pale blue
  (`#e6f3fe`) with deep blue text (`#005bab`).
- **Footer line.** A 1px hairline above it, 10px spacing, with the owner
  on the left and version and date on the right
  ("v12 · Dec 4 · 2 days ago").
- **Header and filters.** The library name at 18px medium, the summary
  line in 12px muted gray beneath it, then the filter buttons. Filters are
  small rectangles with 8px corners and a hairline border; the selected
  one is filled near-black with white text.
- **Dark mode.** If the tool is in dark mode, flip to a dark-gray backing
  and card with light text, and keep the pastel tags at lower brightness
  so they stay readable.

Card order inside, top to bottom: title row with badge, call name, what it
does, use it when, team tags, footer line.

### Text fallback

If the tool can't render a visual, group skills by team and list each one
like this:

**Display name** (`name`) · Updated Dec 2, 2026
What it does, in one sentence.
Use it when: one line.

Put the library header line at the top and any always-applies skills first.

## Adapting to the question

- **They describe a task.** Lead with the one or two skills that fit and
  say why in a sentence. Then offer the full library.
- **They name a team or role.** Show that team's skills first and offer the
  rest.
- **They name a product, brand or client.** Show skills scoped to it plus
  the ones that apply to everything.
- **They ask what's new.** Open the library on New & updated.
- **Nothing fits.** Say so directly, and tell them where to request one
  (`library.request_a_skill`). A gap in the library is worth reporting.

Whenever the answer touches work a customer will see, mention any skill
marked `always_applies: true`, such as a writing or brand check. These are
the skills people use least often by name and need most often.

## What this skill doesn't do

It doesn't run the skills it lists or do the person's task along the way.
It points them to the right skill. If they ask you to do the task anyway,
do it, and tell them which skill would have handled it so they can reach
for it directly next time.

## Done when

The person knows which skills exist for their work, what each one does,
when to use it and how current it is, without opening a single file.
