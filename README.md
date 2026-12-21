# Product Design Skills

Five agent skills for designers to document UX decisions, explore scenarios and prepare component implementation prompts from Figma.

## Install

From the project where you want to use the skills, run the following command. This installs the full collection. Keep the four UX documentation skills together for shared templates and handoffs. You can also install the component skill alone by replacing `--skill '*'` with `--skill figma-to-component-prompt`.

```sh
npx skills add Sabadzma/product-design-skills --skill '*'
```

## Choose a skill

| Skill | When to use it |
| --- | --- |
| [scaffold-ux-docs](skills/scaffold-ux-docs/SKILL.md) | Start a new project with a documentation guide, an empty product overview, and a glossary to fill in later. |
| [ux-docs](skills/ux-docs/SKILL.md) | Turn existing designs, project materials, and agreed decisions into a first set of UX docs. If docs already exist, the agent follows the update workflow. |
| [update-ux-docs](skills/update-ux-docs/SKILL.md) | Capture decisions and concrete scenarios the user raised or selected in a conversation, then update the affected features and references. |
| [explore-ux-scenarios](skills/explore-ux-scenarios/SKILL.md) | Ask explicitly for situations to consider when reviewing a feature, flow, or screen. The skill returns a list in chat and saves scenarios when asked. |
| [figma-to-component-prompt](skills/figma-to-component-prompt/SKILL.md) | Prepare a coding prompt that matches Figma properties, defaults, slots and nested components as closely as possible. The skill leaves the project and design unchanged. |

## Component handoff

Ask “Use `figma-to-component-prompt` to prepare an implementation prompt for this component” and include the Figma link. Optionally add usage examples, motion references or project constraints. Review the decisions and copy the resulting prompt into your coding session. See the [badge example](skills/figma-to-component-prompt/references/examples/badge.md) or the [shared properties for two segmented controls](skills/figma-to-component-prompt/references/examples/segmented-controls.md).

## Example UX documentation workflow

After designing a page list with your agent, you could ask:

1. “Use `ux-docs` to document the Pages flow we just designed.”
2. “Use `explore-ux-scenarios` to list situations we should consider when someone filters the page list.”
3. “Use `update-ux-docs` to record our decision: when filters hide every page, keep the active filters visible and offer Clear filters.”

The resulting `ux-docs/` folder has a product overview and glossary. Each documented feature has a README and can include a `decisions.md` for agreed behavior and a `scenarios.md` for situations worth reviewing. Initial documentation skips scenario files. Explicitly run `explore-ux-scenarios` to discover situations a design might miss, then ask to save the ones worth reviewing.

See the [Benchbook example](skills/ux-docs/references/examples/benchbook/ux-docs/README.md) for a complete set of sample docs.

## Releasing changes

All skills share a version. After changing a skill, run `npm ci` and then `npm run changeset` to describe the change and choose a version bump. Commit the generated changeset with your edits. On GitHub, merge the version pull request when the collection is ready to release.
