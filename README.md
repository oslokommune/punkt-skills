# Punkt Design System Skills

Claude Code plugin with skills for designing, building and developing with the [Punkt design system](https://punkt.oslo.kommune.no/) by Oslo kommune.

> **The skills and evals in this repository are generated. Please don't change them here.**
> `skills/` and `evals/` are mirrored automatically from [`skills/`](https://github.com/oslokommune/punkt/tree/main/skills) and [`skills-evals/`](https://github.com/oslokommune/punkt/tree/main/skills-evals) in oslokommune/punkt on every push to that repository's `main`. Anything committed to them here is overwritten by the next sync.
>
> To change a skill or an eval, open a pull request against the monorepo instead. Pull requests opened here are closed automatically.

Disclaimer: This plugin is somewhat experimental. Use it with care, and always check the generated output manually. AI agents are unpredictable, and errors might occur.

## Skills

### Building with Punkt

| Skill                | Description                                                                                                                                         |
| :------------------- | :-------------------------------------------------------------------------------------------------------------------------------------------------- |
| **punkt-components** | Punkt components in React (`PktButton`) and as web components (`<pkt-button>`): props, attributes, events, slots, forms, CSP, UI strings, upgrading |
| **punkt-css**        | Punkt CSS in any project, including server-rendered HTML: setup, layout, grid, typography, colours, spacing, helper classes, dark mode              |

### Designing with Punkt

| Skill                   | Description                                                                                                        |
| :---------------------- | :----------------------------------------------------------------------------------------------------------------- |
| **punkt-ux-design**     | UX and visual design: principles, page patterns, choosing components, button placement, UI states, data tables     |
| **punkt-form-design**   | Forms: structure, labels and help text, choosing inputs, validation and error messages, multi-step forms, receipts |
| **punkt-ux-writing**    | UX writing and plain language (klarspråk): page text, microcopy, links, messages, formats, alt text                |
| **punkt-accessibility** | Universal design (UU): WCAG 2.1 AA and Webdirektivet, what Punkt handles and what your team must do, testing       |
| **punkt-design-review** | Reviews a page, component, pull request or screenshot against all of the above, with prioritised findings          |

### Developing Punkt

For working on Punkt's own source code in the [monorepo](https://github.com/oslokommune/punkt).

| Skill                  | Description                                                                                   |
| :--------------------- | :-------------------------------------------------------------------------------------------- |
| **punkt-elements-dev** | The Lit web components in `packages/elements`, and the contract that React and Elements share |
| **punkt-react-dev**    | The React components in `packages/react`                                                      |
| **punkt-css-dev**      | The SCSS in `packages/css`, the HTML recipes and the dev pages                                |

## Installation

```
/plugin install punkt-designsystem@dig
```

(Requires access to the Claude marketplace for Digitaliseringsetaten, Oslo kommune)

Working in the Punkt monorepo? The skills are already in its `.claude/skills/`, so turn the plugin off there to avoid loading them twice. In `.claude/settings.local.json`:

```json
{ "enabledPlugins": { "punkt-designsystem@dig": false } }
```

## Usage

Skills are activated automatically by Claude when your request matches what they cover. For example:

- Ask Claude to build a form with Punkt components, and **punkt-components** and **punkt-form-design** kick in
- Ask Claude to review a page or a screenshot, and **punkt-design-review** checks it against the design, writing and accessibility guidelines
- Work on SCSS in the Punkt CSS source, and **punkt-css-dev** provides the conventions and checklists

## Evals

Each skill has at least three eval cases in `evals/`. They check that the right skill fires on a realistic request, and that the answer is correct. Run them from a clone with Claude Code 2.1.269 or later:

```sh
claude plugin eval . --runs 1 --ablation none                          # every case once
claude plugin eval . --tag punkt-form-design --runs 1 --ablation none  # one skill
```

Every run is a real Claude session billed to your account. One pass over every case costs a few dollars. Without `--runs` and `--ablation`, every case runs three times with and without the plugin, which costs tens of dollars. Results land in `evals/results/`, which is gitignored. The HTML report is also published to claude.ai when your account supports it; pass `--no-publish` to keep it local.

How to read the results and write new cases: [evals/README.md](evals/README.md) (in Norwegian).

## Versioning

The plugin version is bumped automatically on push to `main` based on [Conventional Commits](https://www.conventionalcommits.org/). Since pushes come from the mirror, the commit message that drives the bump is the one made in the monorepo.

| Commit prefix | Bump  | Example                                   |
| :------------ | :---- | :---------------------------------------- |
| `feat:`       | minor | `feat: add tooltip component skill`       |
| `fix:`        | patch | `fix: correct accordion example`          |
| `docs:`       | patch | `docs: update README`                     |
| `refactor:`   | patch | `refactor: reorganize css skill sections` |
| `chore:`      | patch | `chore: update metadata`                  |
| `feat!:`      | major | `feat!: rename all skill directories`     |

A `!` after any prefix (e.g. `feat!:`, `fix!:`) triggers a **major** bump.

Commits that don't match a conventional prefix are ignored.

## Maintainers

Team Designsystem, Digitaliseringsetaten, Oslo kommune: [punkt@dig.oslo.kommune.no](mailto:punkt@dig.oslo.kommune.no)
