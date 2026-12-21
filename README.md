# Design system creation. Stage 1

A Claude plugin that builds a **desktop** UI kit and design system in Figma from a mockup, brand files, links or a description of requirements.

## What it produces

- a `tokens` variable collection (color ramps, radii and other raw values)
- a `variables` collection aliasing the tokens: `backgrounds/…`, `texts-and-icons/…`, `strokes/…`
- text styles in a `desktop` group (`desktop/heading-xl`, `desktop/body-m`, …)
- unified atoms, molecules and organisms with `color`, `size`, `state` and `resolution=desktop` properties
- a `design-system` overview section on the canvas (logos, fonts, colors, icons, gaps-system, components)
- a copy of the mockup rebuilt with the new components
- optionally, a W3C DTCG / Tokens Studio JSON export

Mobile and tablet come in later stages.

## Requirements

The Figma connector (MCP) with the `figma-use`, `figma-generate-library` and `figma-create-new-file` skills.

## Install

In Claude Code:

```
/plugin marketplace add andreygorskikh2000-cyber/Design-System-Creation
/plugin install design-system-creation-stage-1@design-system-creation
```

Or copy `skills/design-system-creation-stage-1/` into `~/.claude/skills/`.

## Use

Run `/design-system-creation-stage-1`, or ask Claude to build a UI kit or design system in Figma and attach a Figma mockup link, brand files or your requirements.

## Structure

```
.claude-plugin/
  plugin.json
  marketplace.json
skills/
  design-system-creation-stage-1/
    SKILL.md
README.md
```
