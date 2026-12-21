---
name: "design-system-creation-stage-1"
description: "Design system creation. Stage 1: build a desktop UI kit and design system in Figma (tokens, variables, text styles, unified components) from a mockup, files or the user's requirements."
---

# Design system creation. Stage 1.

This skill is the first stage of building a design system. It produces a **desktop** UI kit in Figma:
- tokens
- variables bound to those tokens
- text styles
- unified atoms, molecules and organisms
- an overview section called "design-system"

It also makes a copy of the user's mockup that uses the new components. Mobile and tablet are left for later stages: every component gets the property `resolution` with the single value `desktop`.

Use it when the user asks to create, build or set up a UI kit or design system in Figma from a mockup, brand files, links or a description of their requirements.

---

## 0. Skills and tools to use

Load these before working in Figma:
- **figma-use**: required before every `use_figma` call.
- **figma-generate-library**: the order for building foundations, variables and components, and how to bind variables.
- **figma-create-new-file**: only if a new file is needed.

Load these when the task needs them:
- **figma-add-prototyping**: interactive component states, such as hover.
- **figma-use-motion**: animation styles, if the system has motion.
- **figma-generate-design**: checking that the components assemble into real screens.
- **figma-code-connect**: only if the user has a codebase to map components to.
- **figma-spec**: only if the user asks for written guidelines.

Figma tools:
- Call `create_session` first.
- Read the file with `get_metadata`, `get_screenshot`, `get_variable_defs`, `search_design_system` and `get_libraries`.
- Call `save_file_version` before big changes.
- Use `get_screenshot` to check the result after each section.
- If the user wants usage rules stored with the library, use `get_library_guidelines` and `update_library_guidelines`.

Community Figma plugins such as Tokens Studio or Phosphor Icons can't be run from here. Make the output compatible with them instead (see steps 6 and 10).

---

## 1. Collect the inputs

1. Check what the user's first message included: files (brand guides, PDFs, images), links (websites, references) and Figma links (mockups).
2. If it has no files or Figma mockup link, ask the user to attach them.
3. If the user has none, ask them to describe their requirements. Give a short hint of what to cover: colors, fonts, elements, corner radii, margins, gaps, grid.

## 2. Write the requirements list

Analyse every file and link the user attached. Pull every requirement that applies to the design system into one list. That includes colors, fonts and sizes, element shapes, corner radii, margins, gaps, grid, tone and any explicit dos and don'ts. Show the list to the user. If two sources contradict each other, ask the user which one wins.

## 3. Audit the mockup (if one was sent)

Read the mockup with `get_metadata` and `get_screenshot`. Then compare elements that do the same job:
1. buttons
2. links and tabs
3. text fields, drop-downs, text areas
4. cards
5. CTA sections
6. navigation elements: menus, footers, inner page menus
7. headings that play the same role
8. repeated colors

For each group, list the differences: size, height, padding, radius, font, weight, color, stroke, shadow, icon placement.

**Rule for unifying elements:** when elements with the same role don't match, build one unified version. For each characteristic, use the value that repeats most often across the other elements or across most of the repeated elements. The requirements list from step 2 takes priority over the mockup.

If there's a tie, a contradiction, or real doubt about how to build the unified version, **ask the user**. Don't guess.

Use the same rule to merge repeated colors into one palette: close shades become one token.

## 4. Ask before building

1. **Icon source:** ask which the user prefers:
   - taken from the mockup
   - uploaded as a file
   - an open-source icon set such as Phosphor Icons. To use one, install it from npm (for example `@phosphor-icons/core`), read its SVG files, and create each icon in Figma with `figma.createNodeFromSvg`.
2. **Logo:** take it from the mockup or the files. If there is none, ask the user.
3. Show a short plan: the unified decisions from step 3, the palette, the type scale and the component list. Wait for the user's OK.

---

## 5. Naming rules (apply everywhere)

- Every name starts with a lowercase letter. Spaces between words become `-`. This covers properties, property values, mockups, text styles, font style groups, tokens and variables. Examples: `primary-button`, `heading-xl`, `texts-and-icons/primary`.
- Use `/` only for Figma grouping. In code it becomes CSS variables such as `--texts-and-icons-primary`.
- **Exception:** canvas section names keep spaces and punctuation and simply start with a lowercase letter, for example `buttons, links and tabs`.

## 6. Tokens and variables

1. **Tokens first:** create a variable collection named `tokens` with the raw values:
   - the color palette, as color ramps such as `blue/500` and `neutral/100`
   - radii, such as `radius/s`, `radius/m`, `radius/l`
   - any other raw values the components need
2. **Variables next:** create a collection named `variables`. Every variable aliases a token, in three groups:
   1. `backgrounds/…`
   2. `texts-and-icons/…`
   3. `strokes/…`
3. Don't add light or dark **modes** to the variables. Light and dark are component variants (step 8).
4. **Don't create spacing tokens** in this stage.
5. Bind every fill, text color, icon color and stroke in the components to a variable. Never use raw hex values.

## 7. Text styles

1. Build text styles from the unified headings and body text from step 3, together with any font requirements from step 2.
2. Put them all in a font style group named `desktop`. Name each style by its role and size, for example `desktop/heading-xl`, `desktop/heading-l`, `desktop/body-m`, `desktop/caption-s`, `desktop/button-m`.
3. Use the names from section 5, all lowercase.
4. If the user has given more text style requirements, follow them; they override these defaults.

## 8. Components (standard full set, desktop)

**Common properties:** use only the ones that make sense for each component.
- `color`: `light`, `dark`. These are real variants, so each component has a light version and a dark version.
- `size`: `xl`, `l`, `m`, `s`, `xs`
- `resolution`: `desktop`. This is the only value in this stage, and every component has this property.
- `state`: `default`, `hover`, `inactive`, `error`, `filled`, `active`, `selected`, `compressed`, `expanded`

**Atoms**
- Buttons: primary, secondary, tertiary or ghost, and icon button.
- Links, tabs, pagination, breadcrumbs.
- Other elements: checkbox, radio, toggle, badge, tag or chip, tooltip, avatar, divider, loader or progress bar, icons.

**Molecules:** text field, text area, drop-down, drop-down option, search field, and cards (each card type found in the mockup).

**Organisms:** menu (header), footer, inner page menu (if the mockup has one), and CTA sections. Add any other repeated section types found in the mockup.

Build the atoms first, then the molecules from atom instances, then the organisms from molecule and atom instances. Use auto layout throughout.

## 9. The "design-system" section on the canvas

**Placement**
- If there is a mockup, place the `design-system` section next to it on the same page.
- If there is no mockup, create a page named `ui kit` and place it there.

**Columns, from left to right.** Each item is its own Figma section. The sections in one column are stacked from top to bottom, and the columns sit side by side:

| Column | Sections, from top to bottom |
|---|---|
| 1 | `logos` · `fonts` · `colors` · `icons` · `gaps-system` |
| 2 | `buttons, links and tabs` (including pagination and breadcrumbs) · `other elements` |
| 3 | `text-fields, text areas, drop-downs and options` · `cards` |
| 4 | `navigation elements` (menu, footer, inner page menu) |
| 5 | `organisms` (CTA sections and similar) |

**Spacing**
- 120 px between sections, horizontally and vertically.
- Inside each section: 80 px padding from the section's edges.
- 120 px between component sets.
- 40 px between the variants inside one component set.
- Each component set has a text heading above it.

**Colors of the overview**
- The outer `design-system` section has the background fill `#292929`.
- Every inner section (`logos`, `fonts`, `colors`, … `organisms`) has the background fill `#1E1E1E`.
- All descriptive text is white (`#FFFFFF`): section names, component set headings, labels, values, variable and token names, and the font names and style names in the `fonts` section.
- These overview colors are for the documentation only. They are not tokens or variables, and the check in step 11 doesn't count them as hardcoded colors.

**fonts:** show a sample of each text style, labelled with its name and values.

**colors:** show a swatch for each variable, grouped as backgrounds / texts-and-icons / strokes, labelled with the variable name and the token it points to.

**gaps-system:** label the section `desktop`. It documents spacing only and doesn't create tokens.
- Group **vertical spacing**, with a heading. Merge the gaps between the mockup's sections with its inner vertical gaps and margins. Draw each value as a **blue** bar sized to the value, with its number next to it.
- Group **horizontal spacing**, with a heading. Merge the horizontal gaps and margins the same way. Draw each value as a **purple** bar sized to the value, with its number next to it.
- **Unify the values:** merge similar values into the one used most often (118 and 120 both become 120). Keep **at most 8 values per group**. If there are more, keep merging the two closest values until 8 are left.

## 10. Mockup copy and export

1. Duplicate the mockup and place the copy next to the original. In the **copy**, swap the raw elements for instances of the new components and apply the text styles and variables. Leave the original unchanged. Name the copy using the rules in section 5.
2. Optionally export the tokens and variables as a JSON file in W3C DTCG / Tokens Studio format, using the same names. Send it to the user. This file never changes anything in Figma.

## 11. Check and finish

1. Take a screenshot of every section and of the mockup copy.
2. Check that:
   - no hardcoded colors remain in the components (the overview colors from section 9 are allowed)
   - the overview uses `#292929` for the `design-system` section, `#1E1E1E` for the inner sections and white for all descriptive text
   - every name follows section 5
   - every component has `resolution=desktop`
   - the spacing and the column layout match section 9
   - the copy looks the same as the original, apart from the unified elements
3. Tell the user:
   - what was unified, and which values won
   - what you asked about and what they decided
   - anything you left for a later stage, such as mobile or tablet
