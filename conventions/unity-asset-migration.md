# Unity asset migration

This convention defines the workflow for renaming and moving Unity assets. Use the [project file organization convention](unity-project-organization.md) to determine asset ownership, names, and target paths.

## Contents

- [Boundaries](#boundaries)
- [Migration workflow](#migration-workflow)
  - [1. Get approval for the feature or category](#1-get-approval-for-the-feature-or-category)
  - [2. Build the migration map](#2-build-the-migration-map)
  - [3. Rename assets according to the map](#3-rename-assets-according-to-the-map)
  - [4. Move and validate assets](#4-move-and-validate-assets)
  - [5. Completion](#5-completion)

## Boundaries

- Do not edit, rename, or move scripts, assembly definitions, or their folders. Read code to check dependencies.
- Preserve the user's existing changes, behavior, serialized values, save IDs, GUIDs, references, importer settings, prefab inheritance, and instance overrides. The only exception is synchronizing instance names in step 3.
- Use Unity asset operations to rename and move assets. When performing file operations outside the Editor, rename or move their existing `.meta` files accordingly.
- Do not commit or check in changes. The user does this after reviewing them.

## Migration workflow

### 1. Get approval for the feature or category

- Determine asset owners and target locations.
- Check dependencies to distinguish assets owned by the selected feature from shared assets and assets owned by other features.
- Present the feature or category, selected variants, and proposed migration scope to the user. A migration can cover a subset of variants.
- Include renaming and moving the selected assets and the necessary updates to their references and instance names in the scope.
- Get approval for the scope before making changes. If the user has already approved this scope, no further approval is needed.

### 2. Build the migration map

- Inspect pending changes to establish the initial state.
- Create a temporary map outside the project with these entries:

```text
Current path → New name → Target path
```

- Record dependent changes in the map, including scenes where instance names need to be synchronized and assets whose references need updating.
- Resolve name and path conflicts before applying the map.
- Check code and assets for dependencies on names and paths: string-based loading, Editor tools, and animation bindings.
- If no usages of an asset are found during the checks, add it to a list for the user to review, including its current path. Finding no usages is not a reason to delete the asset automatically: the user decides what to delete and what to keep for future use.
- If migrating an asset requires a script change, leave the asset in place and explain why to the user.
- If changes outside the approved scope are needed, get approval to extend the scope before making those changes.

### 3. Rename assets according to the map

- Apply the new names from the map.
- After renaming a prefab, update its root GameObject name according to the [file organization rules](unity-project-organization.md#gameobjects-in-a-prefab).
- Find instances of each renamed prefab in project scenes and update the part of their root GameObject names that corresponds to the prefab name.
- If an instance name includes a qualifier identifying its variant or purpose, preserve that qualifier. Do not replace the entire instance name with the prefab name.
- Save the modified scenes.

### 4. Move and validate assets

- Move assets according to the map.
- Update dependent references outside code if the migration requires it.
- Delete old folders only when they are empty.
- Compare the result with the map and verify that names and locations follow the project file organization convention.
- Verify that the data and properties listed in [Boundaries](#boundaries), including GUIDs and references, have been preserved.
- Check for unintended changes relative to the initial state.
- Wait for importing to finish, then check the Console.

### 5. Completion

- After validation, delete the temporary map.
- Do not create separate reports or permanent migration maps.
- In the work summary, mention only blockers, skipped assets, or required checks that were not completed, if any.
- Also provide the list of assets for which no usages were found, if any, in the work summary. Present it in chat without a separate report file.
