# Skill library

A skill that shows your team every AI skill you've built, laid out as
cards: what each one does, when to use it, who owns it, and when it was last
updated. Ask "show me the skill library" and everyone sees the same list,
whichever AI tool they use.

## What's in the folder

- `SKILL.md`: the instructions the AI follows.
- `skills-registry.yaml`: your list of skills. It ships with example
  entries; replace them with your own.

## Set it up

1. Fill in `skills-registry.yaml`. One entry per skill, written for the
   people who'll read the cards. Set `added` and `last_updated` for each.
2. Add it to your AI tool:
   - **Claude:** add the `skill-library` folder as a skill, with the
     registry inside it.
   - **ChatGPT:** create a Project or custom GPT for your team, paste the
     body of `SKILL.md` into its instructions, and upload
     `skills-registry.yaml` as a file.
   - **Other tools:** put the body of `SKILL.md` in the tool's custom or
     system instructions and attach the registry file.
3. Ask: "show me the skill library."

## Keep it current

The library is only as useful as the registry. Whoever changes a skill
updates its entry in the same sitting. If your AI tool keeps version
history for skills, the library reads the last-updated date from there.
Otherwise it uses `last_updated` in the registry.

Built by [Ghost Brief](https://ghostbrief.co).
