# Unity Agent Template

Conventions for standardizing game development tasks in Unity that can be automated or accelerated with an AI agent. The rules are written as agent instructions, defining consistent approaches to project organization, coding, localization, and documentation.

[AGENTS.md](AGENTS.md) specifies which conventions apply to each task.

## Contents

- [Installation](#installation)
- [Versioning](#versioning)
- [Conventions](#conventions)

## Installation

Copy the instructions into an existing Unity project without cloning this repository:

1. Download an archive of this repository and extract it.
2. Copy `AGENTS.md` and the `conventions/` folder into the Unity project root, alongside `Assets/`, `Packages/`, and `ProjectSettings/`.
3. If the project already has an `AGENTS.md`, merge these instructions into it while preserving the project's existing rules.

```text
YourUnityProject/
  AGENTS.md
  conventions/
    VERSION.txt
  Assets/
  Packages/
  ProjectSettings/
```

Place the files directly in the project root, without an additional `unity-agent-template/` folder. They become part of the project's existing repository.

## Versioning

[conventions/VERSION.txt](conventions/VERSION.txt) contains the version of the entire convention set and `AGENTS.md`. It is copied with the `conventions/` folder, allowing you to identify the installed version without Git history. This number does not reflect local changes to project rules.

Use the `MAJOR.MINOR.PATCH` format:

| Component | When to change it |
| --- | --- |
| **Major** | Existing requirements or structure change in a way that requires reviewing local adaptations when updating. |
| **Minor** | New rules or conventions are added without revising existing requirements. |
| **Patch** | Wording, examples, or errors are corrected without changing requirements. |

## Conventions

| Convention | Purpose |
| --- | --- |
| [File organization](conventions/unity-project-organization.md) | Asset and GameObject naming, feature organization, and folder structure. |
| [Asset migration](conventions/unity-asset-migration.md) | Renaming and moving existing assets to follow the project organization rules. |
| [C# code style](conventions/unity-csharp-conventions.md) | Naming, attributes, member order, semantic grouping, and Unity lifecycle methods. |
| [Localization](conventions/unity-localization.md) | Collection organization, key naming, translation preparation, and localization usage in code. |
| [Project documentation](conventions/unity-user-documentation.md) | Structure and formatting of tutorials and system references for Unity Editor users. |
