# Project documentation

- [Purpose and audience](#purpose-and-audience)
- [File organization](#file-organization)
- [Writing and formatting](#writing-and-formatting)
- [Documentation types](#documentation-types)
  - [Tutorial](#tutorial)
    - [Screenshots](#screenshots)
  - [System reference](#system-reference)
    - [Tables](#tables)

## Purpose and audience

Documentation helps readers understand system behavior, configure systems, and complete tasks in the Unity Editor. It is intended for readers who work with the Editor but do not necessarily read code.

## File organization

- Keep all project documentation in `Assets/_Project/Docs/`.
- Group documents into folders by topic, such as `Docs/Player/`. When needed, divide topics into subtopics in nested folders, such as `Docs/Player/Movement/`.
- Keep images in the `_Images/` folder of the corresponding topic or subtopic, such as `Docs/Player/Movement/_Images/`.
- Follow the general [project organization](unity-project-organization.md) rules for file and folder names.
- Name documentation files using `DOC_Topic_DocType[_Subtopic][_Context].md`. Square brackets mark optional segments and are not part of the name.

| Segment | Meaning |
| --- | --- |
| `DOC` | Documentation prefix |
| `Topic` | Main topic |
| `DocType` | `Tutorial` or `Reference` |
| `Subtopic` | Subtopic; multiple segments separated by `_` when needed |
| `Context` | Tutorial task or clarification of the reference content |

Example:

```text
Assets/_Project/Docs/
  Player/
    DOC_Player_Tutorial_CreateCharacter.md
    DOC_Player_Reference.md
    Movement/
      DOC_Player_Tutorial_Movement_ConfigureJump.md
      DOC_Player_Reference_Movement.md
      _Images/
```

## Writing and formatting

- Before writing or changing a document, check the behavior being described against the current code.
- Use the [Google developer documentation style guide](https://developers.google.com/style), starting with its [highlights](https://developers.google.com/style/highlights). Do not apply Google product-specific rules. If rules conflict, project conventions take precedence over Google's recommendations.
- Document and section titles must identify their topic or task.
- Add a linked table of contents at the beginning of every document and update it when headings change.
- Use Markdown. Use relative links to navigate between documents and their sections, and relative paths for embedded images.
- Specify the location of prefabs, scenes, ScriptableObjects, and other project files as a text path from the project root, formatted as `inline code`, without a hyperlink. If only the asset's name matters, the full path is not needed.
- Explain system responsibilities and observable results in language familiar to the reader. Describe system behavior at the gameplay level; include implementation details only when needed to understand that behavior.
- Use lists for conditions, consequences, exceptions, alternatives, and other distinct items that are easier to read individually than in a paragraph. Use numbered lists for sequential actions.
- Use the same term for the same concept throughout the documentation.
- Use interface element labels exactly as displayed in the Unity Editor. In text, lists, and tables, format the names of fields, groups, buttons, menu items, dropdown values, objects, components, and assets as `inline code`. No additional formatting is needed in headings. Also format file and folder paths as `inline code`.
- If a term needs an explanation, explain it before using it in subsequent explanations. Highlight the term in **bold** in its definition.

## Documentation types

The outlines below show content order and hierarchy, not mandatory section titles. Include parts marked with "if" when the stated conditions apply; do not include the markers in the document.

### Tutorial

A tutorial introduces the reader to a particular system capability through a practical task. It helps the reader understand the purpose of the parts involved, their relationships, and where to find the main settings, and leads to a clear practical result.

```text
Tutorial title
Brief description of the goal and final result
Table of contents

Completing the task
├─ If the task has one stage:
│  └─ Numbered list of actions
└─ If the task has several meaningful stages:
   └─ A section for each stage
      └─ Numbered list of actions
```

- Define the tutorial's scope by its learning goal. Do not try to cover every system capability and its functions; separate tutorials may address different learning goals.
- Do not include a separate description of the starting state or a preparation section. Introduce the required assets, tools, and their locations directly in the steps where they are used.
- Guide the reader through one chosen scenario without branching the steps into numerous "if" conditions and alternative approaches.
- Explain the purpose of the current action and the expected result. Leave detailed explanations of operating principles and all settings to the reference.
- Provide all actions and explanations needed to achieve the learning goal without requiring the reader to consult the reference. Do not require completing other tutorials before or during this one. Repeat brief explanations and necessary actions in the current document when needed.
- Check that the tutorial is complete: can the reader achieve the stated result while remaining in this document?
- Use screenshots where they help readers find interface elements, understand an action, or verify a result.

#### Screenshots

- Place screenshots next to the relevant steps. Explain in the text what readers should look for.
- If the required images are missing, leave placeholders in the draft describing what should be shown.
- After preparing the draft, provide the author with a list of required screenshots. For each screenshot, specify its location in the document, the required content, and the Editor state.
- Help the author prepare the required Editor state. When needed, work through the relevant steps together, preparing each screenshot in sequence.
- Once the images are available, replace the placeholders with them and check that the text matches the interface shown.

### System reference

A system reference is a self-contained description of how a system works and its available settings and actions within a defined topic. It helps readers understand the system or find the description of an individual element without following preparatory instructions.

```text
Reference title
Brief description of the system and its purpose
Table of contents

[If subsequent sections rely on shared principles or concepts]
Explain them

Describe Inspector elements in their displayed order
[If there are groups — divide into subsections using their names]
├─ [If elements rely on principles or concepts not yet explained]
│  Explain them
├─ Table of fields and other elements
└─ [If there are buttons] Table of buttons
```

- Do not include preparatory steps, step-by-step instructions, or links to tutorials. Describe requirements and dependencies as properties of the system; you may link to references for related systems for more detailed explanations.
- If there are groups, repeat this structure in each subsection; otherwise, use it without subdivision. Use nested subsections for nested Inspector groups.
- Within the system being described, cover visible Inspector elements: fields, lists, buttons, indicators, and other controls.
- Explain what each element means and the result of changing or using it.
- Use a spatial diagram when it helps explain directions, angles, relative positions, or object movement. Create one if no suitable diagram exists. Place the diagram immediately before its explanation, and place both before the descriptions of Inspector elements that depend on it. In the explanation, define the labels and describe the relationships shown, using the same names as in the diagram.

#### Tables

Describe Inspector fields and buttons in separate tables.

- **Field table:**
  - Use the columns:
    - In the `Field` cell, use the exact element label from the Inspector.
    - In the `Description` cell, explain the field's purpose.
  - State units or scale if the value could otherwise be interpreted ambiguously.
  - For numeric fields, explain the effect of increasing or decreasing the value if it is not obvious from the definition, especially for coefficients, multipliers, and sensitivity settings.
  - For enums:
    - In the `Description` cell, list the available values after the field's purpose and explain the behavior for each value.
    - Start each enum option on a new line using `<br>` and the `•` marker, and format its Inspector label as `inline code`: ``<br>• `Automatic` — the system selects the target automatically.``
  - Include an expandable field of a serialized type in the table with a brief description of its purpose.
  - Describe nested fields in a separate `Field` / `Description` table in a subsection named after the parent field's Inspector label, placed after the parent table. Repeat this structure for further nesting levels.
- **Button table:**
  - Use the columns:
    - In the `Button` cell, use the exact button label from the Inspector.
    - In the `Description` cell, explain the action and result of pressing the button.
