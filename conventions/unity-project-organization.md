# Unity project file organization

This convention defines naming for project-owned assets and GameObjects and the folder structure of a Unity project.

## Contents

- [Naming](#naming)
  - [Asset type prefixes](#asset-type-prefixes)
  - [UI prefabs](#ui-prefabs)
  - [Models](#models)
  - [GameObjects in a prefab](#gameobjects-in-a-prefab)
- [Folder structure](#folder-structure)
  - [General rules](#general-rules)
  - [Features and categories](#features-and-categories)
  - [Feature folders](#feature-folders)
  - [Shared assets](#shared-assets)

## Naming

- Do not use spaces in project-owned filenames or GameObject names.
- Use `PascalCase` for words and `_` to separate logical name segments.
- An asset's name must make sense regardless of its folder.
- Name scripts and types according to the [C# convention](unity-csharp-conventions.md).
- Name documents according to the [documentation convention](unity-user-documentation.md#file-organization).

For asset types in the [prefix table](#asset-type-prefixes), use this scheme:

```text
Prefix_Owner[_Context][_Variant]
```

Square brackets mark optional segments and are not part of the name.

| Segment | Meaning |
| --- | --- |
| `Prefix` | Asset type |
| `Owner` | Feature or scope that owns the asset |
| `Context` | Asset role within its feature or scope |
| `Variant` | Difference between asset variants |

- The context can contain multiple segments separated by `_`. In `P_Shop_Popup_Offer_Christmas`, `Shop` identifies the owner, `Popup_Offer` is the context, and `Christmas` is the variant.
- Do not repeat information already conveyed by the prefix or context. For ScriptableObject configuration assets, use `SO_Player` instead of `SO_Player_Config`; the context must clarify the purpose, as in `SO_Player_Movement`.

### Asset type prefixes

| Prefix | Type |
| --- | --- |
| `P_` | Prefab |
| `SO_` | ScriptableObject asset |
| `M_` | Material |
| `PM_` | Physics material (3D or 2D) |
| `T_` | Texture or sprite |
| `SCN_` | Scene |
| `SFX_` | Sound effect |
| `BGM_` | Music |
| `VFX_` | Visual effect |
| `ANIM_` | Animation clip |
| `AC_` | Animator Controller or Animator Override Controller |

### UI prefabs

Choose `Owner` based on prefab ownership:

| Ownership | `Owner` | Example |
| --- | --- | --- |
| A specific feature | Feature name | `P_Shop_Popup_Offer`, `P_Economy_Widget_Wallet` |
| Basic UI without a specific feature | `UI` | `P_UI_Control_ButtonPrimary`, `P_UI_Popup_Base` |

Use the prefab's role as the first segment of `Context`:

| Role | Meaning | Example |
| --- | --- | --- |
| `Screen` | Full-screen UI state | `P_Shop_Screen_Main` |
| `Popup` | Modal or semi-modal window | `P_Shop_Popup_ConfirmPurchase` |
| `Panel` | Large part of a screen or popup | `P_Shop_Panel_ProductDetails` |
| `Widget` | Small UI block that displays data or provides related controls | `P_Character_Widget_Stats` |
| `Item` | UI element that represents one entry in a list or grid | `P_Shop_Item_Product` |
| `Control` | Basic interactive component | `P_UI_Control_ButtonPrimary` |

### Models

- Do not use an asset type prefix for FBX and other model files.
- Include the feature or scope and the model's role in the name: `Shop_Counter.fbx`, `Character_Backpack.fbx`.
- Use the `P_` prefix for a prefab containing a model.
- If you need to distinguish a prefab containing a model from other prefabs, add `Model` to the context: `P_Shop_Counter_Model`.

### GameObjects in a prefab

- Give the root GameObject the same name as the prefab asset.
- Name child GameObjects by their role within the prefab, without repeating the feature or scope name.
- For UI objects, you can use short role prefixes: `BTN_`, `TXT_`, `IMG_`.
- For gameplay objects, names such as `Visual`, `Collider`, `SpawnPoint`, and `InteractionArea` are usually enough.
- If an abbreviation is unclear, spell out the name.

Example:

```text
P_Shop_Popup_Offer
  Background
  Content
  TXT_Title
  IMG_Icon
  BTN_Close
```

## Folder structure

### General rules

- Keep project-owned assets in `Assets/_Project`, separate from third-party assets, plugins, and imported packages.
- Organize assets by features.
- Use `PascalCase` without spaces for folder names.
- For special folders, use the names defined by the relevant conventions: `_Project`, `_Shared`, `_Images`, and so on.
- Place documentation and its images according to the [documentation convention](unity-user-documentation.md#file-organization).

Example folder structure:

```text
Assets/_Project/
  Features/
  Scenes/
  Scripts/
  Docs/
```

| Content | Location |
| --- | --- |
| Features and their categories | `Assets/_Project/Features/` |
| Scenes that do not belong to a specific feature | `Assets/_Project/Scenes/` |
| Scenes belonging to a specific feature | `Scenes/` in the feature folder |
| Code, if it is not split into assemblies by feature | `Assets/_Project/Scripts/` |
| Feature code, if code is split into assemblies by feature | `Scripts/` in the feature folder |
| Documentation | `Assets/_Project/Docs/` |

### Features and categories

- Place feature folders in `Features/`.
- Keep each feature's assets in its folder, except for code and documentation, whose locations are defined separately.
- You can group related features into categories. In `Features/Characters/Enemies/Zombie/`, `Characters/` and `Enemies/` are categories, and `Zombie/` is the feature.
- A category is unnecessary for a single feature.

### Feature folders

Within a feature, group assets by type. Example folder structure:

```text
Assets/_Project/Features/
  MyFeature/
    Art/
      Animations/
      Materials/
      Models/
      Sprites/
      Textures/
      VFX/
    Configs/
    Prefabs/
      UI/
    Scenes/
    Scripts/
```

- Simplify the hierarchy when nested folders do not help separate assets.
- You can keep one or two assets in the nearest parent folder: textures in `Art/`, or in the feature folder if there are no other asset groups.
- If `Art/` contains only one asset type, use a folder named after that type, such as `Textures/`, without an additional `Art/` level.
- If a feature has both gameplay and UI prefabs, keep UI prefabs in `Prefabs/UI/`, including when simplifying the hierarchy.
- If all of the feature's prefabs are UI prefabs, keep them directly in `Prefabs/`.

### Shared assets

Use by multiple features does not make an asset shared if it has a specific owner.

| Ownership and usage | Location |
| --- | --- |
| An asset belongs to a specific feature | That feature's folder |
| Features with a common category use an asset without a specific owner | `_Shared/` under the nearest common category |
| Features without a common category use an asset without a specific owner | `Features/_Shared/` |

If weapon models do not belong to a separate weapon feature but are used by both `Zombie` and `Skeleton`, place them in `_Shared/` under their common category, `Enemies/`:

```text
Assets/_Project/Features/Characters/Enemies/
  Zombie/
  Skeleton/
  _Shared/
    Models/
```

- Within `_Shared/`, group assets by type and simplify nesting as described in [Feature folders](#feature-folders).
- In a shared asset's name, use the common scope as `Owner`: for example, `M_Enemies_Dissolve` for a material used by several enemy types.
- For basic UI prefabs, use `Owner = UI` as described in [UI prefabs](#ui-prefabs).
