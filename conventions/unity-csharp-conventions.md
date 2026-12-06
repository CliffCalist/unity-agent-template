# C# code style for Unity

## Contents

- [General rules](#general-rules)
- [Naming](#naming)
- [Attributes](#attributes)
  - [Attribute placement](#attribute-placement)
  - [Odin Inspector](#odin-inspector)
- [Code organization](#code-organization)
  - [Types per file](#types-per-file)
  - [Member order](#member-order)
  - [Semantic grouping and regions](#semantic-grouping-and-regions)
  - [Unity lifecycle methods](#unity-lifecycle-methods)
- [Script example](#script-example)

## General rules

- Follow [Microsoft's C# coding conventions](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/coding-style/coding-conventions). If rules conflict, this convention takes precedence.
- Use the C# version and features supported by the project.

## Naming

| Element | Format | Example |
| --- | --- | --- |
| Constants (`const`), including local constants, and `static readonly` fields, regardless of accessibility | `UPPER_SNAKE_CASE` | `MAX_HEALTH`, `DEFAULT_OFFSET` |
| Types, methods, properties, events | `PascalCase` | `PlayerMovement`, `TakeDamage`, `CurrentHealth`, `DamageTaken` |
| Public fields, excluding `const` and `static readonly` | `PascalCase` | `MaxHealth` |
| Private fields, excluding `const` and `static readonly` | `_camelCase` | `_currentHealth` |
| Local variables, excluding `const`, and parameters | `camelCase` | `damageAmount` |

- Name `bool` fields and properties so that the name reads as an answer to a question. Use prefixes such as `is`, `has`, and `can`: `_isGrounded`, `HasTarget`, `CanAttack`.
- Name an event after what happened; usually, use the past tense: `DamageTaken`.
- Do not add the `On` prefix to event names.
- If you need to indicate when an event is raised relative to an action, use `Pre` and `Post`: `PreDamageTaken`, `PostDamageTaken`.
- Start event handler method names with `On`: `OnDamageTaken`.

## Attributes

### Attribute placement

- Place `[SerializeField]` and `[SerializeReference]` on the same line as the field declaration.
- Place all other attributes above the field, each on a separate line.

```csharp
[Min(0f)]
[SerializeField] private float _acceleration = 5f;

[Min(0f)]
[SerializeField] private float _maxSpeed = 10f;
```

### Odin Inspector

If the project uses Odin Inspector:

- Keep attributes that express the script's requirements for serialization, validation, allowed values, or hiding internal data in code.
- Keep `[HideInInspector]` in code if hiding serialized data is part of the script's intent.
- Configure purely visual Inspector presentation through Odin Visual Designer: groups, headers, labels, units, prefixes, and spacing. Do not add attributes for these purposes to the script, whether they belong to Unity or Odin.

## Code organization

### Types per file

- Prefer one type per `.cs` file.
- The filename must match the type name: `PlayerMovement.cs` contains `PlayerMovement`.
- If only the file's main type uses a type, you can nest it with the `private` modifier.
- If other systems use the type, place it in its own file.

### Member order

Arrange member categories in this order:

1. Fields displayed in the Inspector, excluding `const` and `static readonly`.
2. Fields and auto-implemented properties not displayed in the Inspector, excluding `const` and `static readonly`. This includes fields with `[HideInInspector]` regardless of accessibility, and auto-implemented properties, including those with only `get` or restricted access to `set`.
3. Constants (`const`) and `static readonly` fields, regardless of accessibility.
4. Properties with a custom implementation of at least one accessor.
5. Events.
6. Methods.
   1. Constructors.
   2. Unity lifecycle methods, if the type is a Unity component, in `#region Lifecycle`.
      - Declaration order in code: `OnValidate`, `Awake`, `Start`, `OnEnable`, `OnDisable`, `Update`, `LateUpdate`, `FixedUpdate`, `OnApplicationPause`, `OnDestroy`. This is not Unity's execution order.
      - Place other lifecycle methods near those with related purposes, preserving the relative order of the listed methods.
   3. Initialization methods.
   4. Other methods.
7. Nested types.

- Omit categories that are absent from the type.

### Semantic grouping and regions

- Within each category, organize related members into semantic groups.
- Separate categories and groups with blank lines according to the table below. Apply the specified counts as totals, without adding them together.
- Attributes and the field declaration form a single block: do not separate them with blank lines.
- Mark the main semantic groups of methods with regions named by purpose, such as `#region Acceleration` and `#region Braking`.
- A region can contain one or more semantic groups.
- Do not nest regions.

| Boundary | Number of blank lines |
| --- | --- |
| Between member categories | 3 |
| Between semantic groups within a category, except methods | 2 |
| Between semantic groups of methods | 3 |
| Between Inspector fields within the same semantic group | 1 |

### Unity lifecycle methods

- Show the sequence of actions through calls to methods named by purpose.
- Place the implementation of those actions in the corresponding semantic groups outside `Lifecycle`.

## Script example

```csharp
using System;
using UnityEngine;

public class PlayerMovement : MonoBehaviour
{
    [Min(0f)]
    [SerializeField] private float _acceleration = 5f;

    [Min(0f)]
    [SerializeField] private float _maxSpeed = 10f;


    [Min(0f)]
    [SerializeField] private float _braking = 8f;

    [Min(0f)]
    [SerializeField] private float _stopThreshold = 0.01f;



    [HideInInspector]
    [SerializeField] private float _currentSpeed;
    private float _externalAcceleration;
    public bool IsAccelerating { get; set; }



    private const float MIN_SPEED = 0f;
    private static readonly Vector3 LOCAL_FORWARD = Vector3.forward;



    public float CurrentSpeed => _currentSpeed;



    public event Action Stopped;



    #region Lifecycle

    private void Awake()
    {
        Initialize();
    }

    private void Update()
    {
        UpdateAcceleration();
        UpdateBraking();
        Move();
    }

    #endregion



    private void Initialize()
    {
        _currentSpeed = MIN_SPEED;
        _externalAcceleration = 0f;
        IsAccelerating = false;
    }



    #region Acceleration

    private void UpdateAcceleration()
    {
        if (!IsAccelerating)
        {
            return;
        }

        var acceleration = CalculateAcceleration();
        _currentSpeed = Mathf.Clamp(
            _currentSpeed + acceleration * Time.deltaTime,
            MIN_SPEED,
            _maxSpeed);
    }

    private float CalculateAcceleration()
    {
        return _acceleration + _externalAcceleration;
    }



    public void SetExternalAcceleration(float acceleration)
    {
        _externalAcceleration = acceleration;
    }

    #endregion



    #region Braking

    private void UpdateBraking()
    {
        if (IsAccelerating || _currentSpeed <= MIN_SPEED)
        {
            return;
        }

        _currentSpeed = Mathf.MoveTowards(
            _currentSpeed, MIN_SPEED, _braking * Time.deltaTime);

        if (_currentSpeed <= _stopThreshold)
        {
            Stop();
        }
    }

    private void Stop()
    {
        _currentSpeed = MIN_SPEED;
        Stopped?.Invoke();
    }

    #endregion



    #region Movement

    private void Move()
    {
        transform.Translate(LOCAL_FORWARD * _currentSpeed * Time.deltaTime);
    }

    #endregion
}
```
