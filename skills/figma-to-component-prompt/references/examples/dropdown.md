# Dropdown contract excerpt

In this fictional example the design calls the control “Dropdown”. The designer confirmed that choosing a row sets a persistent value. The project already has a single-select primitive.

```markdown
Use the existing Select in ui/Select.tsx. The confirmed task is selecting one value. Exclude command execution and search. The consumer owns the selected value and supplies options. Preserve the existing label association, focus ring and keyboard behavior.

The detached instance exposes no verifiable property definitions. Use the existing controlled API provisionally and compare names, defaults and slot support once the definition becomes available.

<Select label="Sort by" options={sortOptions} value={sortKey} onChange={setSortKey} />

The design shows a 280px instance inside a sidebar. Its parent controls width. The library definition is inaccessible, so the default width is unresolved. Recommend the existing Select width policy.

In the keyboard story, open the list, move the highlight and press Escape. Verify the original selection remains, focus returns to the trigger and no change event fires. Reopen and commit a different option. Verify one event with its key and the updated visible and accessible value after the parent responds.
```
