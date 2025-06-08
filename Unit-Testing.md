## Command-Line Arguments

These arguments can be passed when launching RimWorld or your test runner to control automated test behavior and filtering.

| Argument     | Description                                                                 |
|--------------|-----------------------------------------------------------------------------|
| `--pid`      | Specifies the Package ID of the mod to test (must match `packageId` in `About.xml`) |
| `--test`     | Runs all unit tests automatically after RimWorld completes its startup sequence |
| `--where`    | Supplies an expression string to filter which tests are executed (see Expression Syntax below) |

### Example
```text
RimWorldWin64.exe --pid "MyMod.PackageId" --test --where "status == Failed || category == Debug"
```

## Expression Syntax

This syntax is used to define filters via command-line arguments for selecting unit tests based on metadata like category, type, or method.

### Features

- Supports logical expressions using metadata fields
- Combines conditions with boolean logic `&&` and `||`
- Compatible with both predefined properties and custom metadata attributes
- Matches by equality, inequality, or regex
- Property names are case-insensitive
- Expression tokens are case-sensitive

Property: `class`
Operator: `==`
Token: `MyMod.MyClass`
```text
--where "class == MyMod.MyClass"
```

---

### Properties

You can filter by the following:

| Property    | Alias         | Description |
|-------------|---------------|-------------|
| `category`  |               | A custom metadata tag used to group related tests |
| `method`    |               | The name of the test method |
| `class`     |               | The name of the class the test method belongs to |
| `namespace` |               | The full namespace of the test |
| `type`      | `TestType`    | A classification of when the test runs (see below) |
| `status`    | `Status`      | The current or last known status of a test result |
| `*`         |               | Any user defined attribute that inherits from MetaDataAttribute |

### TestType

| Value          | Description |
|----------------|-------------|
| `MainMenu`     | Tests that run from the main menu, before a map is generated |
| `Playing`      | Tests that run while the game is active (on an existing map) |
| `PostGameExit` | Tests that run after the game session ends and has exited to main menu |

### Status

| Value      | Description |
|------------|-------------|
| `Failed`   | Test completed and failed |
| `Passed`   | Test completed and passed |
| `NotRun`   | Test has not yet been executed |
| `Canceled` | Test was manually canceled before completion |
| `Skipped`  | Test was skipped (typically by the user inside the test method if certain conditions were not met) |
| `Pending`  | Test is queued or waiting to be ran |

### Comparison Operators

| Operator   | Meaning                          |
|------------|----------------------------------|
| `==`       | Equals                           |
| `!=`       | Not equals                       |
| `=~`       | Matches regex/pattern            |
| `!~`       | Does **not** match regex/pattern |
| `equals`   | Alias for `==`                   |
| `notequals`| Alias for `!=`                   |
| `matches`  | Alias for `=~`                   |
| `nomatches`| Alias for `!~`                   |

### Boolean Operators

| Operator | Meaning                  |
|----------|--------------------------|
| `&&`     | Logical AND (both true)  |
| `||`     | Logical OR (either true) |
| `and`    | Same as `&&`             |
| `or`     | Same as `||`             |
---

### Examples

```text
"category == Gameplay && type != MainMenu"
"status == Failed || status == Skipped"
"method =~ ^TestDraw.* && namespace == MyMod.Tests"
"category == Pathing && status != Passed"
"type == Playing && (status == Failed || status == NotRun)"