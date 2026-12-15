# XactCore

> **Status: initial draft (2026-12-11).** Built from the project token export, saved design system notes, and the persona docs. Anything marked `TODO: confirm` could not be verified and needs an owner to check it. Patterns and rules the team has defined so far will be added later.

## 1. What XactCore is

XactCore is the shared design system for all Xactimate Online applications, including XO2 and Xactimate Admin. It has three connected parts:

- **Figma library** ("XactCore (MUI Figma Library)"): MUI's own component kit with variables mapped to MUI roles. The older "MUI - Admin" library is Figma-only and is still used in some existing design files, but it is **not** the source for new work.
- **Code theme** ("XactCore theme"): the MUI theme the apps use. Use "XactCore theme", not "XO2 theme". XO2 is the product name.
- **Documentation**: this file, plus documentation tools still being evaluated.

Code is the source of truth. The Figma library should match the XactCore theme.

- **Base:** MUI v7 (`TODO: confirm` formally).
- **Adoption:** the Online and Admin teams use XactCore.
- **Topaz:** the dev team's internal component library. It is being phased out in favor of MUI.

## 2. Who this file is for

PMs, designers, developers, and AI agents. If you are an AI agent, follow section 3 as rules.

## 3. Ground rules

1. **Default to MUI.** Use the MUI component and the MUI role (primary, error, text.secondary, and so on) unless there is a good reason not to.
2. **Document every deviation.** If XactCore departs from stock MUI, say so in this file (see section 5 for current deviations).
3. **No hardcoded values.** Do not use raw hex codes, spacing, or type values. Use theme tokens, so dark mode and future brand updates work. A hardcoded white background stays white in dark mode.
4. **Use the XactCore Figma library for new work.** "MUI - Admin" is an older Figma-only library with no matching theme in code. Some existing design files still use its components. Don't use its components, typography styles or color variables in new designs. When you edit an existing design, `TODO: confirm` whether to swap its components to XactCore or leave them. **Open decision.**
5. **Big visual changes need review.** Run any dramatic visual shift past the PM and the product designer first.
6. **Accessibility:** target WCAG 2.1 AA (contrast, visible focus, keyboard access, correct ARIA).
7. **Icons: Rounded style only. This rule is strict.** Every icon must be the Rounded style of Google's [Material Icons](https://fonts.google.com/icons?icon.set=Material+Icons). Do not use the Filled, Outlined, Sharp, or Two tone styles, and do not use icons from other sets.
   - **Only approved exceptions:** the `file_export` export icon (a Material Symbols icon) and the FileIcon component (both in section 6). Nothing else is exempt.
   - **No Rounded icon fits?** Do not substitute another style or set. Request a custom icon through the component request process. `TODO: confirm` the intake steps.
   - **In code,** the Rounded style is the `Rounded` suffix on `@mui/icons-material` imports, for example `@mui/icons-material/DeleteRounded` (MUI v7 icons docs: https://v7.mui.com/material-ui/icons/).
   - **Filled vs outlined is a separate, open decision.** Some icons (roughly a quarter, by eyeball estimate, not counted) come in two forms as separate icons in the same Rounded style, for example Favorite (filled) and Favorite Border (outlined). This rule sets the style (Rounded), not the form. The icon recognition study is still deciding where each form is used. `TODO: confirm` the exact `@mui/icons-material` import names for the border forms.
8. **Do not guess.** If a token, state, or component is missing, flag it. Do not invent a value.

## 4. Naming

| Term | Meaning |
|---|---|
| XactCore | The design system (Figma library, theme, docs) |
| XO2 | The Next Xactimate Online. It encompasses everything below |
| XOR | The current Xactimate Online React surrounding/projects experience |
| XOW | The next-generation Xactimate Online estimate writer |
| XCOW | The next-generation XactContents Online |
| Xactimate Desktop | Legacy app. Its statuses and patterns do not automatically carry over to XO2 |
| Xactimate Admin | A Xactimate Online application that uses XactCore. It gets its own extension library on top of XactCore |
| Sketch | The 3D CAD drawing tool inside Xactimate (not a design tool). It is currently being redesigned for XO2 |

## 5. Tokens

### 5.1 Structure

- Colors come from **primitive ramps** (for example `blue700`), which feed **semantic roles** (for example `primary.main`), which feed **component tokens** (for example the Alert tokens).
- The code export uses flat camelCase keys (for example `primaryStatesHover`). `TODO: confirm` how these map to Figma variable paths.
- Source export: `mui-xactcore-tokens_color.json`, dated 2026-11-09. **Later changes may not be in it** (see 5.6). Treat the JSON in the repo as the source of truth.

### 5.2 Primitive ramps

| Ramp | Used for | Anchor step (light / dark) |
|---|---|---|
| blue | primary | blue700 / blue200 |
| lightBlue | info | lightBlue700 / lightBlue400 |
| green | success | green800 / green400 |
| red | error | red700 / red500 (stock MUI values) |
| orange | warning | orange800 / orange400 (stock MUI values) |
| purple | secondary | purple500 / purple200 (stock MUI values). Temporary: the team has no use case for the secondary color role yet. This color may change when one comes up |

Custom ramps (blue, lightBlue, green) were generated in OKLCH. Hue is held constant to the base hex, and lightness and chroma follow MUI's numbered progression. Success is anchored at 800, not 700.

### 5.3 Semantic colors

Values from the JSON export.

| Role | Light: main / dark / light / contrast text | Dark mode: main / dark / light / contrast text |
|---|---|---|
| primary | #1b64bd / #0755ab / #5292e6 / #ffffff | #93baee / #5292e6 / #dde7f4 / #000000dd |
| secondary | #9c27b0 / #7b1fa2 / #ba68c8 / #ffffff | #ce93d8 / #ab47bc / #f3e5f5 / #000000dd |
| error | #d32f2f / #c62828 / #ef5350 / #ffffff | #f44336 / #d32f2f / #e57373 / #ffffff |
| warning | #ef6c00 / #e65100 / #ff9800 / #ffffff | #ffa726 / #f57c00 / #ffb74d / #000000dd |
| info | #103c71 / #001738 / #4574b2 / #ffffff | #6693ce / #103c71 / #84ace1 / #000000dd |
| success | #008000 / #005f00 / #24b320 / #ffffff | #50bf4a / #0d910b / #73ca6c / #000000dd |

Dark mode uses its own color set. It is not an inverted copy of light mode.

| Role | Light | Dark |
|---|---|---|
| text.primary / secondary / disabled | #000000dd / #00000099 / #00000060 | #ffffff / #ffffffb2 / #ffffff60 |
| background.default | #ffffff | #121212 |
| divider | #0000001e | #ffffff1e |

Paper elevation (0 to 24) is all #ffffff in light mode. In dark mode it steps from #121212 (0) up to #383838 (20 to 24).

Each role also has interaction-state tokens: `StatesHover`, `StatesSelected`, `StatesFocus`, `StatesFocusVisible`, `StatesOutlinedBorder`. They are the role color at a set opacity.

### 5.4 Component tokens (from the export)

| Component | Tokens | Light / dark |
|---|---|---|
| Alert | `componentsAlert{Error,Warning,Info,Success}{Color,Background}` | See 5.5 |
| Accordion | `componentsAccordionBackground` | #f7f7f7 / #1e1e1e |
| Drawer | `componentsDrawerBackground` | #f7f7f7 / #1e1e1e |
| Card (outlined) | `componentsCardOutlinedBackground` | #ffffff / #121212 |

The export also has tokens for Rating, Avatar, Input (standard, filled, outlined), Switch, Chip (default), Tooltip, Backdrop, AppBar, Breadcrumbs, Stepper, Snackbar, and the native scrollbar. These are MUI-structured.

**New custom token: `background.recessed`.** It has no MUI equivalent. It is not in the 2026-11-09 export. **Needs:** light and dark values, a description, which components use it, and usage guidelines. `TODO: add`

### 5.5 Alert tokens (export values)

| Severity | Light text / background | Dark text / background |
|---|---|---|
| error | #5f2120 / #fdeded | #f4c7c7 / #391c1c |
| warning | #663c00 / #fff4e5 | #ffe2b7 / #3f2d13 |
| info | #1b2e47 / #e5f6fd | #cdddf3 / #212b38 |
| success | #0e470c / #edf7ed | #c7e9c4 / #1c321b |

**Documented deviations from stock MUI:**

- Dark mode, standard variant: background coefficient is 0.75 (custom). Text coefficient stays at MUI's stock 0.6.
- Dark mode, success and info: uses a lighter ramp step (300), matching MUI's convention of going about two steps lighter in dark mode.
- Light mode follows MUI's stock defaults. `TODO: confirm` that the light-mode info and success values above (taken from the 2026-11-09 export) match this.

### 5.6 Known gaps in the token export

- The export predates two later fixes: Alert interaction-state tokens for primary, info, and success now use XO's custom colors (not stock MUI), and the lightGreen/400 primitive was corrected to #9CCC65. `TODO: confirm` these are in the repo JSON.
- Contrast ratios in the team's notes were self-calculated with the WCAG luminance formula. They have not been checked with a tool. Do not cite them as verified.
- Project-status color tokens are in progress (see the Chip entry in section 6).
- Spacing, typography, radius, and shadow tokens: not documented here yet. `TODO: add`.

## 6. Components

Status values: **Defined** (documented here), **In progress**, **Token only** (a token exists but no definition yet).

| Component | Definition | Usage guidelines | Status |
|---|---|---|---|
| Alert | MUI Alert with XactCore color tokens and the deviations in 5.5 | Use for in-page feedback. `TODO: add` severity guidance | In progress |
| Accordion | MUI Accordion with a custom background token | `TODO: add` | Token only |
| Drawer | MUI Drawer with a custom background token | `TODO: add` | Token only |
| Card (outlined) | MUI Card, outlined variant, with its own background token | `TODO: add` | Token only |
| Chip (project status) | A custom variant of the MUI Chip for project status | See below | In progress |
| FileUploader | Drop zone for uploading files. States: Idle, Active, Loading, Populated, Error | See below | In progress |
| FileIcon | Colored, labeled file-type icon. The label and color can be swapped | Use for media thumbnails, file previews, and AI chat. Do not use in menus | Defined |
| Export icon | The Material Symbols `file_export` icon. It is not in `@mui/icons-material`, so it comes in as an SvgIcon | Use for every export action (menus, Projects page, Sketch). The menu label names the file type | Defined |
| Dialog | One-off dialog variants are being consolidated into a few core templates | `TODO: add` once the templates are chosen. Which dialogs change is still to be decided | In progress |
| Avatar, Input, Switch, Rating, Tooltip, Snackbar, Stepper, Breadcrumbs, AppBar, Backdrop | MUI components with XactCore component tokens | Follow MUI defaults. `TODO: add` XactCore-specific guidance | Token only |

### Chip (project status)

- Status uses an outlined chip, not plain text.
- Colors: blue, green, orange, and grey only. Yellow is not used.
- Keep as many statuses neutral (grey) as possible. Color only the ones that need action or attention.
- Neutral statuses use the default MUI chip's own variables. State and element variables follow the default MUI chip structure.
- Planned custom tokens are named like `projectStatus.completed`, not mapped to feedback colors. These are scoped to XO2 for now.
- Status color values are not final (to be reviewed with the product designer and PM). `TODO: confirm` before use.
- A red badge on "New" is an open question for dev, because it departs from MUI's default chip. It is not part of the color handoff.

### FileUploader

- Show the accepted file types and the upload limit as a persistent line under the helper text, in every state. This matters most in the Error state.
- Duplicate files offer three actions: **Overwrite**, **Rename**, **Skip**.
- With several duplicates, **Review one by one** shows an alert per file (not a dialog), and **Rename all** shows one text field per file.
- Renaming is manual. The user types the new name (no auto-rename).
- Overwrite has an "Applies to" dropdown: "This item only" or "Project". What "Project" means is not confirmed (`TODO: confirm`). Its supporting text is still a placeholder.

## 7. Adding a new component

From the working agreement with the lead dev (draft process):

- A component is **one-off unless the design says it is reusable.**
- Rule of thumb: promote it to the system at **3 or more uses**, or sooner if the reuse is known upfront.
- There are two kinds of reusable component: **app-only** (developers decide) and **system-wide and generic** (the design system owns it).
- Designs call out a new reusable component for about 2 months. A ticket blocks the feature until the component is built.
- New designs can use **temporary ("temp") Figma components** first. Once the design is final, the component is added to the system and built in code.
- The system and codebase get audited now and then. Promoting a component after the fact is fine.
- Request intake: the design systems team keeps a component request tracker. `TODO: confirm` the process, statuses, and link.

## 8. Patterns and rules

*To be added by the design systems team.* Known items to bring in:

- Disabled-action messaging (in progress with the documentation team, planned as a sortable table in Confluence).
- Dialog templates.
- Any other patterns and rules defined so far.

## 9. Open questions

- **Icon import names:** the Rounded rule uses the Material Icons set, where the outlined form of an icon is a separate icon (for example Favorite Border). What are the exact `@mui/icons-material` import names for these border forms? (`@mui/icons-material` covers Material Icons only, not Material Symbols.)
- `background.recessed` is missing its values, description, and component usage (see 5.4).
- Does the token export in the repo include the later Alert and lightGreen fixes (see 5.6)?
- What are the exact mappings between Figma variable paths and code token keys?
- Where will this file live long term, and in which documentation tool?
- Is MUI v7 confirmed in the codebase?
- **Open decision:** when someone edits an existing design that uses "MUI - Admin" components, do they swap to XactCore components, swap only as part of planned migration work, or leave them?

## Changelog

- 2026-12-11: Initial draft.
