# Carbon Editor Styling

Carbon Editor Styling adds specialized content editors to the Neos CMS inspector. The editors help editors enter
CSS-related values such as text sizes, borders, border radii, spacing, background sizes, and durations.

## Requirements

- Neos CMS 8.3 or newer
- Neos UI 8.3 or newer

## Installation

```bash
composer require carbon/editor-styling
```

Clear the Neos caches and reload the Neos backend after installation.

## Using an editor

Add the editor to a property in a `NodeTypes.*.yaml` file:

```yaml
"Vendor.Site:Content.Example":
  properties:
    headline:
      type: string
      ui:
        label: i18n
        inspector:
          group: "settings"
          editor: "Carbon.Editor.Styling/TextInput"
          editorOptions:
            placeholder: "Enter a headline"
            type: "text"
            maxlength: 120
```

Every property should use a value type that matches the content it stores:

- `string` for CSS values and text
- `integer` for numeric values and durations

The editor name has the form `Carbon.Editor.Styling/<EditorName>`.

### Configuration precedence

Each editor has package defaults and optional global defaults in `Settings.yaml`. A property can override individual
values with `editorOptions`:

```yaml
"Vendor.Site:Content.Example":
  properties:
    backgroundSize:
      type: string
      ui:
        inspector:
          editor: "Carbon.Editor.Styling/BackgroundSize"
          editorOptions:
            allowPixel: true
            allowPercentage: true
            allowContain: false
            allowCover: false
            allowAuto: true
```

The effective order is:

1. Editor defaults
2. Global configuration
3. Property-level `editorOptions`

To configure one editor for all properties, add a frontend configuration entry:

```yaml
Neos:
  Neos:
    Ui:
      frontendConfiguration:
        "Carbon.Editor.Styling.TextInput":
          type: "text"
          debounce: 500
```

## Text input

Editor name:

```text
Carbon.Editor.Styling/TextInput
```

Use this editor for a single text or number value. It supports placeholders, units, debounced updates, passwords,
minimum and maximum values, and optional empty values.

```yaml
email:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/TextInput"
      editorOptions:
        type: "email"
        placeholder: "name@example.com"
        allowEmpty: true

columns:
  type: integer
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/TextInput"
      editorOptions:
        type: "number"
        allowFloat: false
        min: 1
        max: 12
        unit: null
```

| Option                     | Default  | Description                                                              |
| -------------------------- | -------- | ------------------------------------------------------------------------ |
| `allowEmpty`               | `true`   | Allows an empty value. This option is mainly relevant for number inputs. |
| `allowFloat`               | `false`  | Allows decimal numbers for number inputs.                                |
| `debounce`                 | `500`    | Delay in milliseconds before changes are committed.                      |
| `disabled`                 | `false`  | Disables the input.                                                      |
| `max`                      | `null`   | Maximum number value.                                                    |
| `min`                      | `null`   | Minimum number value.                                                    |
| `placeholder`              | `''`     | Placeholder text.                                                        |
| `setFocus`                 | `false`  | Focuses the input after it is rendered.                                  |
| `title`                    | `null`   | Optional title displayed by the input.                                   |
| `type`                     | `'text'` | HTML input type, such as `text`, `number`, `email`, or `password`.       |
| `unit`                     | `null`   | Unit shown next to the input.                                            |
| `allowMakePasswordVisible` | `true`   | Allows password fields to switch between hidden and visible text.        |

## Text area with character counter

Editor name:

```text
Carbon.Editor.Styling/TextAreaWithCounter
```

Use this editor for longer text and optional character limits.

```yaml
summary:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/TextAreaWithCounter"
      editorOptions:
        minRows: 3
        maxRows: 12
        showCounter: true
        warningLengthMin: 100
        errorLengthMin: 50
        warningLengthMax: 180
        errorLengthMax: 220
        maxlength: 220
        allowLineBreaks: true
```

| Option             | Default | Description                                           |
| ------------------ | ------- | ----------------------------------------------------- |
| `disabled`         | `false` | Disables the text area.                               |
| `maxlength`        | `null`  | Maximum number of characters accepted by the browser. |
| `readonly`         | `false` | Makes the value read-only.                            |
| `placeholder`      | `''`    | Placeholder text.                                     |
| `minRows`          | `2`     | Minimum number of visible rows.                       |
| `maxRows`          | `24`    | Maximum number of visible rows.                       |
| `expandedRows`     | `6`     | Number of rows used for the expanded text area.       |
| `showCounter`      | `true`  | Shows the character counter.                          |
| `countPlaceholder` | `false` | Counts the placeholder as text in the counter.        |
| `allowLineBreaks`  | `true`  | Allows Enter to insert line breaks.                   |
| `warningLengthMin` | `null`  | Warns below this character count.                     |
| `errorLengthMin`   | `null`  | Shows an error below this character count.            |
| `warningLengthMax` | `null`  | Warns above this character count.                     |
| `errorLengthMax`   | `null`  | Shows an error above this character count.            |

The counter counts grapheme clusters when the browser supports `Intl.Segmenter`; otherwise it falls back to JavaScript
string length.

## Border

Editor name:

```text
Carbon.Editor.Styling/Border
```

This editor creates a complete CSS border value.

```yaml
border:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/Border"
      editorOptions:
        allowWidth: true
        allowStyle: true
        allowColorPicker: true
        allowColorInput: true
        allowCurrentColor: true
        allowTransparent: true
        convertPxToRem: true
        minBorderWidth: 0
        maxBorderWidth: 20
        borderStyles:
          solid: true
          dashed: true
          dotted: true
          double: false
```

Examples of stored values:

```text
1px solid #ff0000
0.125rem dashed currentColor
0
```

| Option              | Default                            | Description                                                   |
| ------------------- | ---------------------------------- | ------------------------------------------------------------- |
| `allowEmpty`        | `true`                             | Allows an empty value.                                        |
| `allowWidth`        | `true`                             | Shows the border width control.                               |
| `allowStyle`        | `true`                             | Shows the border style control.                               |
| `allowColorPicker`  | `true`                             | Allows choosing a color with the visual picker.               |
| `allowColorInput`   | `true`                             | Allows entering a hexadecimal color manually.                 |
| `allowCurrentColor` | `true`                             | Allows `currentColor`.                                        |
| `allowTransparent`  | `false`                            | Allows `transparent`.                                         |
| `defaultColor`      | `'currentColor'`                   | Initial or fallback color.                                    |
| `presetColors`      | `[]`                               | Additional hexadecimal colors shown in the color menu.        |
| `borderStyles`      | solid/dashed/dotted/double enabled | Enables or disables border styles.                            |
| `convertPxToRem`    | `false`                            | Converts the stored width from px to rem using 16 px per rem. |
| `minBorderWidth`    | `0`                                | Minimum width in pixels.                                      |
| `maxBorderWidth`    | `100`                              | Maximum width in pixels.                                      |
| `disabled`          | `false`                            | Disables the editor.                                          |
| `readonly`          | `false`                            | Makes the value read-only.                                    |
| `placeholder`       | `''`                               | Placeholder text for the color input.                         |

Setting `allowEmpty: true` and clearing the width stores an empty value.

## Border radius

Editor name:

```text
Carbon.Editor.Styling/BorderRadius
```

Use this editor for a uniform radius, separate corner radii, or an organic shape.

```yaml
borderRadius:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/BorderRadius"
      editorOptions:
        allowMultiple: true
        allowOrganic: true
        allowFullRounded: true
        allowPercentage: true
        convertPxToRem: true
        preview: true
        previewAspectRatio: 1.5
        min: 0
        max: 40
```

Examples of stored values:

```text
12px
12px 4px 12px 4px
50%
calc(infinity * 1px)
```

| Option               | Default                  | Description                                              |
| -------------------- | ------------------------ | -------------------------------------------------------- |
| `allowEmpty`         | `false`                  | Allows the radius to be cleared.                         |
| `allowMultiple`      | `false`                  | Allows separate values for each corner.                  |
| `allowOrganic`       | `false`                  | Adds the dialog for organic corner shapes.               |
| `allowFullRounded`   | `false`                  | Allows the editor to set a fully rounded value.          |
| `allowPercentage`    | `false`                  | Allows percentage values.                                |
| `convertPxToRem`     | `false`                  | Converts stored pixel values to rem using 16 px per rem. |
| `preview`            | `true`                   | Shows a live preview.                                    |
| `previewAspectRatio` | `null`                   | Aspect ratio used by the expanded preview.               |
| `min`                | `0`                      | Minimum radius in pixels.                                |
| `max`                | `24`                     | Maximum radius in pixels.                                |
| `fullRoundedValue`   | `'calc(infinity * 1px)'` | CSS value used for the fully rounded mode.               |
| `disabled`           | `false`                  | Disables the editor.                                     |
| `readonly`           | `false`                  | Makes the value read-only.                               |
| `placeholder`        | `''`                     | Placeholder text.                                        |

In percentage mode, `min` and `max` do not restrict values. The available range is 0–100 percent.

## Spacing

Editor name:

```text
Carbon.Editor.Styling/Spacing
```

Use this editor for margin or padding values. It can store one value or values for selected sides.

```yaml
padding:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/Spacing"
      editorOptions:
        allowMultiple: "top right bottom left"
        allowSync: true
        convertPxToRem: true
        min: 0
        max: 999

margin:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/Spacing"
      editorOptions:
        allowMultiple: "top bottom"
        allowSync: false
```

Examples of stored values:

```text
24px
1.5rem
16px 8px
16px 8px 16px 8px
```

| Option           | Default | Description                                                                                                     |
| ---------------- | ------- | --------------------------------------------------------------------------------------------------------------- |
| `allowEmpty`     | `false` | Allows an empty value.                                                                                          |
| `allowMultiple`  | `false` | Allows values for multiple sides. Use `true` for all sides or a string such as `'top right'` to restrict sides. |
| `allowSync`      | `true`  | Enables synchronized horizontal and vertical values.                                                            |
| `convertPxToRem` | `false` | Converts stored pixel values to rem using 16 px per rem.                                                        |
| `min`            | `0`     | Minimum value in pixels.                                                                                        |
| `max`            | `999`   | Maximum value in pixels.                                                                                        |
| `disabled`       | `false` | Disables the editor.                                                                                            |
| `readonly`       | `false` | Makes the value read-only.                                                                                      |
| `placeholder`    | `''`    | Placeholder text.                                                                                               |

`min` and `max` are always interpreted in pixels, even when values are stored as rem.

## Background size

Editor name:

```text
Carbon.Editor.Styling/BackgroundSize
```

Use this editor to create a `background-size` value.

```yaml
backgroundSize:
  type: string
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/BackgroundSize"
      editorOptions:
        allowPixel: true
        allowPercentage: true
        allowContain: true
        allowCover: true
        allowAuto: true
        min: 1
        max: null
        minPercent: 1
        maxPercent: 100
```

Examples of stored values:

```text
1920px
50%
cover
contain
auto
```

| Option            | Default | Description                |
| ----------------- | ------- | -------------------------- |
| `allowPixel`      | `true`  | Allows pixel values.       |
| `allowPercentage` | `true`  | Allows percentage values.  |
| `allowContain`    | `true`  | Allows `contain`.          |
| `allowCover`      | `true`  | Allows `cover`.            |
| `allowAuto`       | `true`  | Allows `auto`.             |
| `min`             | `1`     | Minimum pixel value.       |
| `max`             | `null`  | Maximum pixel value.       |
| `minPercent`      | `1`     | Minimum percentage value.  |
| `maxPercent`      | `100`   | Maximum percentage value.  |
| `disabled`        | `false` | Disables the editor.       |
| `readonly`        | `false` | Makes the value read-only. |
| `placeholder`     | `''`    | Placeholder text.          |

At least one of `allowPixel`, `allowPercentage`, `allowContain`, `allowCover`, and `allowAuto` must be enabled.
`minPercent` and `maxPercent` are used only for percentage values; `min` and `max` apply to pixel values.

## Timestamp

Editor name:

```text
Carbon.Editor.Styling/Timestamp
```

Use this editor for a duration stored as an integer number of seconds.

```yaml
duration:
  type: integer
  ui:
    inspector:
      editor: "Carbon.Editor.Styling/Timestamp"
      editorOptions:
        min: 0
        max: 3600
        subtractFromMax: 10
```

The editor displays hours, minutes, and seconds depending on the configured range and the current value.

| Option            | Default | Description                                                      |
| ----------------- | ------- | ---------------------------------------------------------------- |
| `disabled`        | `false` | Disables the editor.                                             |
| `readonly`        | `false` | Makes the value read-only.                                       |
| `min`             | `0`     | Minimum duration in seconds.                                     |
| `max`             | `null`  | Maximum duration in seconds.                                     |
| `subtractFromMax` | `10`    | Subtracts this number from `max` when enforcing the upper limit. |
