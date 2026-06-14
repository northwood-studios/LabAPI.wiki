# Style Properties Reference

Complete reference for all styling properties available on DisplayKit elements.

Properties can be changed using their setter or with extension methods.
Click the arrow for code and visual guides.

> [!TIP]
> See also: [USS Properties](https://docs.unity3d.com/6000.4/Documentation/Manual/UIE-USS-SupportedProperties.html#flex-layout).
> DisplayKit doesn't support all properties.

# Table of Contents

- [Background](#background-backgrounddata)
- [Flex](#flex-flexdata)
- [Align](#align-aligndata)
- [Size](#size-sizedata)
- [Spacing](#spacing-spacingdata)
- [Border](#border-borderdata)
- [Position](#position-positiondata)
- [Transform](#transform-transformdata)
- [Display](#display-displaydata)
- [Text](#text-textdata)
- [Available Fonts](#available-fonts-fonttype)

---

# Background (`BackgroundData`)

Controls the element's background appearance.

| Property | Type         | Description      |
|----------|--------------|------------------|
| `Color`  | `StyleColor` | Background color |

<details>
<summary>Properties</summary>

```csharp
element.Background.Color = Color.blue;
element.Background.Color = new Color(1f, 0f, 0f, 0.5f); // Semi-transparent red
```

</details>

<details>
<summary>Extensions</summary>

```csharp
element.WithBackground(Color.blue);

// Hex codes are accepted (#RGB or #RGBA or #RRGGBB or #RRGGBBAA)
// If the value is invalid, the previous color is kept
// https://docs.unity3d.com/ScriptReference/ColorUtility.TryParseHtmlString.html
element.WithBackground("#fff");

// Semi-transparent red
element.WithBackground(new Color(1f, 0f, 0f, 0.5f));
```

</details>

<details>
<summary>Visual Guide</summary>

![Background](Images/background-layout.png)

</details>

---

# Flex (`FlexData`)

Controls flexbox layout behavior.

| Property    | Type                       | Description                                               |
|-------------|----------------------------|-----------------------------------------------------------|
| `Grow`      | `StyleFloat`               | How much element grows relative to siblings               |
| `Shrink`    | `StyleFloat`               | How much element shrinks relative to siblings             |
| `Basis`     | `StyleLength`              | Initial size before grow/shrink                           |
| `Direction` | `StyleEnum<FlexDirection>` | Layout direction (Row, Column, RowReverse, ColumnReverse) |
| `Wrap`      | `StyleEnum<Wrap>`          | Whether items wrap to multiple lines (Wrap, NoWrap)       |

> [!TIP]
> See also: [USS Flex Layout](https://docs.unity3d.com/6000.4/Documentation/Manual/UIE-USS-SupportedProperties.html#flex-layout)
> and [flexbox on MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/Guides/Flexible_box_layout/Basic_concepts)

<details>
<summary>Properties</summary>

```csharp
// Element takes all available space
element.Flex.Grow = 1f;

// Column layout
element.Flex.Direction = FlexDirection.Column;

// Prevent shrinking
element.Flex.Shrink = 0f;

// Enable wrapping
element.Flex.Wrap = Wrap.Wrap;

// Set initial size
element.Flex.Basis = Length.Percent(50f);
```

</details>

<details>
<summary>Extensions</summary>

```csharp
// Element takes all available space
element.FillContainer();
// Same as above
element.WithFlexGrow(1).WithFlexShrink(0);

// Column layout
element.FlexColumn();
// Same as above
element.WithFlexDirection(FlexDirection.Column);

// Prevent shrinking
element.WithFlexShrink(0);

// Enable wrapping
element.WithFlexWrap();
// Same as above
element.WithFlexWrap(Wrap.Wrap);

// Set initial size
element.WithFlexBasis(Length.Percent(50));

// Add an element with FlexGrow = 1 and FlexShrink = 0
DisplayElement child = element.AddFullSizeElement();
```

</details>

<details>
<summary>Visual Guide</summary>

![Flex Layout Diagram](Images/flex-layout.png)

</details>

---

# Align (`AlignData`)

Controls alignment of children and self.

| Property         | Type                 | Description                                                                                 |
|------------------|----------------------|---------------------------------------------------------------------------------------------|
| `AlignItems`     | `StyleEnum<Align>`   | Cross-axis alignment of children (FlexStart, Center, FlexEnd, Stretch)                      |
| `JustifyContent` | `StyleEnum<Justify>` | Main-axis distribution (FlexStart, Center, FlexEnd, SpaceBetween, SpaceAround, SpaceEvenly) |
| `AlignSelf`      | `StyleEnum<Align>`   | Override this element's alignment                                                           |
| `AlignContent`   | `StyleEnum<Align>`   | Multi-line content alignment                                                                |

> [!TIP]
> See also: CSS properties [justify-content](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/justify-content)
> [align-items](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-items)
> [align-content](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-content)
> [align-self](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/align-self)

<details>
<summary>Properties</summary>

```csharp
// Center children
element.Align.AlignItems = Align.Center;
element.Align.JustifyContent = Justify.Center;

// Space between items
element.Align.JustifyContent = Justify.SpaceBetween;

// Space items evenly
element.Align.JustifyContent = Justify.SpaceEvenly;

// Stretch items on the cross-axis
element.Align.AlignItems = Align.Stretch;

// This element's on the cross-axis (row: right, column: bottom)
element.Align.AlignSelf = Align.FlexEnd;
```

</details>

<details>
<summary>Extensions</summary>

```csharp
// Center children
element.CenterChildren();
// Same as above
element.JustifyContentCenter().AlignItemsCenter();

// Space between items
element.JustifyContent(Justify.SpaceBetween);

// Space items evenly
element.JustifyContent(Justify.SpaceEvenly);

// Stretch items on the cross-axis
element.AlignItems(Align.Stretch);

// This element's alignment on the cross-axis (row: right, column: bottom)
element.AlignSelf(Align.FlexEnd);
```

</details>

<details>
<summary>Visual Guide</summary>

![Alignment Properties](Images/alignment.png)

</details>

---

# Size (`SizeData`)

Controls element dimensions.

| Property    | Type          | Description    |
|-------------|---------------|----------------|
| `Width`     | `StyleLength` | Element width  |
| `Height`    | `StyleLength` | Element height |
| `MinWidth`  | `StyleLength` | Minimum width  |
| `MinHeight` | `StyleLength` | Minimum height |
| `MaxWidth`  | `StyleLength` | Maximum width  |
| `MaxHeight` | `StyleLength` | Maximum height |

<details>
<summary>Properties</summary>

```csharp
// Fixed size
element.Size.Width = 300f;
element.Size.Height = 200f;

// Size based on the parent element (percentage)
element.Size.Width = Length.Percent(50f);

// Constraints
element.Size.MinWidth = 100f;
element.Size.MaxWidth = 500f;
element.Size.MinHeight = 50f;
element.Size.MaxHeight = 300f;
```

</details>

<details>
<summary>Extensions</summary>

```csharp
// Fixed size
element.WithSize(300, 200);
// Same as above
element.WithWidth(300).WithHeight(200);

// Size based on the parent element (percentage)
element.WithWidth(Length.Percent(50));
// Same as above, but with a scalar
element.WithWidthRatio(0.5f);

// Constraints
element.WithSizeConstraints(100, 500, 50, 300);
// Same as above
element.WithWidthConstraints(100, 500).WithHeightConstraints(50, 300);
// Same as above
element.WithMinWidth(100)
    .WithMaxWidth(500)
    .WithMinHeight(50)
    .WithMaxHeight(300);
```

</details>

<details>
<summary>Visual Guide</summary>

![Size](Images/size-layout.png)

</details>

---

# Spacing (`SpacingData`)

Controls padding and margin.

| Property        | Type          | Description    |
|-----------------|---------------|----------------|
| `MarginTop`     | `StyleLength` | Top margin     |
| `MarginBottom`  | `StyleLength` | Bottom margin  |
| `MarginLeft`    | `StyleLength` | Left margin    |
| `MarginRight`   | `StyleLength` | Right margin   |
| `PaddingTop`    | `StyleLength` | Top padding    |
| `PaddingBottom` | `StyleLength` | Bottom padding |
| `PaddingLeft`   | `StyleLength` | Left padding   |
| `PaddingRight`  | `StyleLength` | Right padding  |

<details>
<summary>Properties</summary>

```csharp
// All margins
element.Spacing.MarginLeft = 10f;
element.Spacing.MarginRight = 10f;
element.Spacing.MarginTop = 20f;
element.Spacing.MarginBottom = 20f;

// All padding
element.Spacing.PaddingTop = 15f;
element.Spacing.PaddingBottom = 15f;
element.Spacing.PaddingLeft = 20f;
element.Spacing.PaddingRight = 20f;

// Individual sides
element.Spacing.PaddingTop = 10f;
element.Spacing.MarginBottom = 5f;
```

</details>

<details>
<summary>Extensions</summary>

The parameter order follows the [CSS syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/margin#syntax).

```csharp
// All margins
element.WithMargin(20, 10, 20, 10); // top, right, bottom, left
// Same as above
element.WithMargin(20, 10, 20); // top, left and right, bottom
// Same as above
element.WithMargin(20, 10); // top and bottom, left and right

// Uniform margin
element.WithMargin(5);

// All padding
element.WithPadding(15, 20, 15, 20); // top, right, bottom, left
// Same as above
element.WithPadding(15, 20, 15); // top, left and right, bottom
// Same as above
element.WithPadding(15, 20); // top and bottom, left and right

// Uniform padding
element.WithPadding(5);

// Individual sides
element.WithPaddingTop(10).WithMarginBottom(5);
```

</details>

<details>
<summary>Visual Guide</summary>

![Spacing](Images/spacing-layout.png)

</details>

---

# Border (`BorderData`)

Controls border appearance.

| Property            | Type          | Description                         |
|---------------------|---------------|-------------------------------------|
| `Color`             | `StyleColor`  | All border colors (sets all sides)  |
| `TopColor`          | `StyleColor`  | Top border color                    |
| `BottomColor`       | `StyleColor`  | Bottom border color                 |
| `LeftColor`         | `StyleColor`  | Left border color                   |
| `RightColor`        | `StyleColor`  | Right border color                  |
| `Width`             | `StyleFloat`  | All border widths (sets all sides)  |
| `TopWidth`          | `StyleFloat`  | Top border width                    |
| `BottomWidth`       | `StyleFloat`  | Bottom border width                 |
| `LeftWidth`         | `StyleFloat`  | Left border width                   |
| `RightWidth`        | `StyleFloat`  | Right border width                  |
| `Radius`            | `StyleLength` | All corner radii (sets all corners) |
| `TopLeftRadius`     | `StyleLength` | Top-left corner radius              |
| `TopRightRadius`    | `StyleLength` | Top-right corner radius             |
| `BottomLeftRadius`  | `StyleLength` | Bottom-left corner radius           |
| `BottomRightRadius` | `StyleLength` | Bottom-right corner radius          |

> [!TIP]
> See also: [USS borders](https://docs.unity3d.com/6000.4/Documentation/Manual/UIE-USS-SupportedProperties.html#box-model)

<details>
<summary>Properties</summary>

```csharp
// Uniform border
element.Border.Color = Color.white;
element.Border.Width = 2f;

// Rounded corners
element.Border.Radius = 8f;

// Individual sides
element.Border.TopColor = Color.red;
element.Border.RightColor = Color.blue;
element.Border.TopWidth = 5f;
element.Border.RightWidth = 2f;

// Individual corners
element.Border.TopLeftRadius = 15f;
element.Border.BottomRightRadius = 15f;

// Card-like appearance
element.Border.Color = new Color(0.5f, 0.5f, 0.5f);
element.Border.Width = 1f;
element.Border.Radius = 10f;
```

</details>

<details>
<summary>Extensions</summary>

The parameter order follows the [CSS syntax](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/border#syntax).

```csharp
// Uniform border
element.WithBorder(2, Color.white);
// Same as above
element.WithBorderWidth(2).WithBorderColor(Color.white);

// Rounded corners
element.WithBorderRadius(8);

// Individual sides
element.WithBorderTop(5, Color.red).WithBorderRight(2, Color.blue);
// Same effect as above (returns BorderData)
element.Border
    .Top(5, Color.red)
    .Right(2, Color.blue);

// Card-like appearance
element.WithBorder(1, new Color(0.5f, 0.5f, 0.5f)).WithBorderRadius(10);

// Non-uniform sides
// The same parameter orders apply to WithBorderColor
element.WithBorderWidth(5, 10); // top and bottom, left and right
element.WithBorderWidth(5, 10, 15); // top, left and right, bottom
element.WithBorderWidth(5, 10, 15, 20); // top, right, bottom, left
```

</details>

<details>
<summary>Visual Guide</summary>

![Border Styles](Images/border-styles.png)

</details>

---

# Position (`PositionData`)

Controls element positioning.

Top, right, bottom and left properties determine the distance from the parent's edges.

Absolute positioning can be used to place an element above other relative-positioned elements in the container.

| Property   | Type                  | Description                        |
|------------|-----------------------|------------------------------------|
| `Position` | `StyleEnum<Position>` | Position mode (Absolute, Relative) |
| `Top`      | `StyleLength`         | Top offset                         |
| `Bottom`   | `StyleLength`         | Bottom offset                      |
| `Left`     | `StyleLength`         | Left offset                        |
| `Right`    | `StyleLength`         | Right offset                       |

> [!TIP]
> See also: [USS positioning](https://docs.unity3d.com/6000.4/Documentation/Manual/UIE-LayoutEngine.html)

<details>
<summary>Properties</summary>

```csharp
// Relative positioning (default)
element.Position.Position = Position.Relative;
element.Position.Top = 10f; // Offset from normal position

// Absolute positioning: the element "floats above" others in the container, doesn't affect their layout
element.Position.Position = Position.Absolute;
element.Position.Top = 50f;
element.Position.Left = 100f;

// Fixed distance from edges
element.Position.Top = 20f;
element.Position.Bottom = 20f;
element.Position.Left = 20f;
element.Position.Right = 20f;

// Percentage-basded positioning (based on the parent's dimensions)
element.Position.Top = Length.Percent(10f);
element.Position.Left = Length.Percent(50f);

// Place an element in the center
element.Position.Position = Position.Absolute;
// Top-left corner of the element in the middle of the parent
element.Position.Top = Length.Percent(10f); // 10% of parent's height
element.Position.Left = Length.Percent(50f); // 50% of parent's width
// Move it back by half of the element's size
element.Transform.Translate = new Translate(Length.Percent(50f), Length.Percent(50f));
```

</details>

<details>
<summary>Extensions</summary>

```csharp
// Relative positioning (default)
element.PositionRelative();
element.WithTop(10); // Offset from normal position

// Absolute positioning: the element "floats above" others in the container, doesn't affect their layout
element.PositionAbsolute().PlaceTopLeft(50, 100);
// Same as above
element.PositionAbsolute()
    .WithTop(50)
    .WithLeft(100);

// Fixed distance from edges
element.WithTop(20).WithBottom(20).WithLeft(20).WithRight(20);

// Percentage-basded positioning (based on the parent's dimensions)
element.WithTop(Length.Percent(10));
element.WithLeft(Length.Percent(50));

// Place an element in the center
element.PositionAbsoluteCenter();
```

</details>

<details>
<summary>Visual Guide</summary>

*Absolute positioning (top/left coordinates) vs Relative positioning (offset based on flow)*

![Positioning Modes](Images/positioning.png)

</details>

---

# Transform (`TransformData`)

Controls element transformations.

The transform origin specifies the point which transformations are applied around.

- If the transform origin is the center, it will scale and rotate around the center.
- If the origin is the top-left corner `(0, 0)`, it will scale and rotate around that corner.

Transforms don't affect the layout of other elements in the hierarchy.
For example, translation offsets an element without affecting other elements in the same container.

Transformations apply in the following order:

1. Scale
2. Rotate
3. Translate

| Property          | Type                   | Description            |
|-------------------|------------------------|------------------------|
| `Translate`       | `StyleTranslate`       | Translation offset     |
| `Scale`           | `StyleScale`           | Scale factor(s)        |
| `Rotate`          | `StyleRotate`          | Rotation angle(s)      |
| `TransformOrigin` | `StyleTransformOrigin` | Transform origin point |

> [!TIP]
> See also: [USS transform](https://docs.unity3d.com/6000.4/Documentation/Manual/UIE-Transform.html) 
> and [transform-origin CSS property](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/transform-origin)

<details>
<summary>Properties</summary>

```csharp
// Scale element
element.Transform.Scale = new Scale(new Vector3(1.5f, 1.5f, 1f));

// Rotate element by angle
element.Transform.Rotate = new Rotate(45f);

// Move element (without affecting other children)
element.Transform.Translate = new Translate(new Vector2(10f, 20f));

// Combine transforms
element.Transform.Scale = new Scale(new Vector3(2f, 2f, 1f));
element.Transform.Rotate = new Rotate(90f);
element.Transform.Translate = new Translate(new Vector2(50f, 50f));

// Transform around center
element.Transform.TransformOrigin = TransformOrigin.Initial();
// Transform around center-top
element.Transform.TransformOrigin = new TransformOrigin(Length.Percent(50f), 0, 0);
```

</details>

<details>
<summary>Extensions</summary>

```csharp
// Scale element
element.Scale(1.5f);
// Same as above (when scaling uniformly)
element.Scale(1.5f, 1.5f);

// Rotate element by angle
element.Rotate(45);

// Move element (without affecting other children)
element.Translate(10, 20);

// Combine transforms
element.Scale(2);
element.Rotate(90);
element.Translate(50f, 50f);

// Transform around center
element.CenterTransformOrigin();
// Transform around center-top
element.WithTransformOrigin(Length.Percent(50), 0);
```

</details>

<details>
<summary>Visual Guide</summary>

![Transform](Images/transform-layout.png)

</details>

---

# Display (`DisplayData`)

Controls element visibility and rendering.

| Property     | Type                      | Description                                 |
|--------------|---------------------------|---------------------------------------------|
| `Display`    | `StyleEnum<DisplayStyle>` | Display mode (Flex, None)                   |
| `Visibility` | `StyleEnum<Visibility>`   | Visibility (Visible, Hidden)                |
| `Opacity`    | `StyleFloat`              | Opacity (0-1)                               |
| `Overflow`   | `StyleEnum<Overflow>`     | Overflow handling (Visible, Hidden, Scroll) |

> [!TIP]
> See also: [different ways to hide an element](https://docs.unity3d.com/6000.4/Documentation/Manual/UIE-best-practices-for-managing-elements.html#different-approaches-to-hiding-an-element)

<details>
<summary>Properties</summary>

```csharp
// Include element in the layout (default)
element.Display.Display = DisplayStyle.Flex;

// Hide element (removes it from the layout)
element.Display.Display = DisplayStyle.None;

// Semi-transparent
element.Display.Opacity = 0.5f;

// Completely transparent (invisible, takes up space, rendering commands are executed)
element.Display.Opacity = 0f;

// Hide overflow
element.Display.Overflow = Overflow.Hidden;

// Show overflow
element.Display.Overflow = Overflow.Visible;

// Visible (default)
element.Display.Visibility = Visibility.Visible;

// Invisible (takes up space, but rendering commands aren't executed)
element.Display.Visibility = Visibility.Hidden;
```

<details>
<summary>Extension</summary>

```csharp
// Include element in the layout (default)
element.WithDisplayFlex();

// Hide element (removes it from the layout)
element.ExcludeFromLayout();

// Semi-transparent
element.WithOpacity(0.5f);

// Completely transparent (invisible, takes up space, rendering commands are executed)
element.WithOpacity(0);

// Hide overflow
element.HideOverflow();
// Same as above
element.WithOverflow(Overflow.Hidden);

// Show overflow
element.WithOverflow(Overflow.Visible);

// Visible (default)
element.Show();
// Same as above
element.WithVisibility(Visibility.Visible);
// Same as above
element.WithVisibility(true);

// Invisible (takes up space, but rendering commands aren't executed)
element.Hide();
// Same as above
element.WithVisibility(Visibility.Hidden);
// Same as above
element.WithVisibility(false);
```

</details>

</details>

<details>
<summary>Visual Guide</summary>

![Display](Images/display-layout.png)

</details>

---

# Text (`TextData`)

Text-specific styling (only applies to `DisplayText`).

| Property           | Type                      | Description                                                                                                              |
|--------------------|---------------------------|--------------------------------------------------------------------------------------------------------------------------|
| `Font`             | `FontType`                | Font family (see Available Fonts below)                                                                                  |
| `FontStyle`        | `StyleEnum<FontStyle>`    | Font style (Normal, Italic, etc.)                                                                                        |
| `FontSize`         | `StyleLength`             | Font size                                                                                                                |
| `Color`            | `StyleColor`              | Text color                                                                                                               |
| `Align`            | `StyleEnum<TextAnchor>`   | Text alignment (UpperLeft, UpperCenter, UpperRight, MiddleLeft, Center, MiddleRight, LowerLeft, LowerCenter, LowerRight) |
| `Wrap`             | `StyleEnum<WhiteSpace>`   | Text wrapping (Normal, NoWrap, Pre, PreWrap)                                                                             |
| `Overflow`         | `StyleEnum<TextOverflow>` | Text overflow (Visible, Ellipsis, Clip)                                                                                  |
| `LetterSpacing`    | `StyleLength`             | Letter spacing                                                                                                           |
| `WordSpacing`      | `StyleLength`             | Word spacing                                                                                                             |
| `ParagraphSpacing` | `StyleLength`             | Paragraph spacing                                                                                                        |
| `OutlineWidth`     | `StyleFloat`              | Text outline width                                                                                                       |
| `OutlineColor`     | `StyleColor`              | Text outline color                                                                                                       |
| `TextShadow`       | `StyleTextShadow`         | Text shadow effect                                                                                                       |

> [!TIP]
> See also: [available fonts](#available-fonts-fonttype)

<details>
<summary>Properties</summary>

```csharp
// Basic styling
textElement.Text.Font = FontType.RobotoBold;
textElement.Text.FontSize = 32f;
textElement.Text.Color = Color.white;

// Alignment
textElement.Text.Align = TextAnchor.MiddleCenter;
textElement.Text.Align = TextAnchor.UpperLeft;

// Spacing
textElement.Text.LetterSpacing = 2f;
textElement.Text.WordSpacing = 5f;
textElement.Text.ParagraphSpacing = 10f;

// Outline effect
textElement.Text.OutlineWidth = 2f;
textElement.Text.OutlineColor = Color.black;

// Text wrapping
textElement.Text.Wrap = WhiteSpace.Normal; // Wrap text
textElement.Text.Wrap = WhiteSpace.NoWrap; // Don't wrap

// Overflow
textElement.Text.Overflow = TextOverflow.Ellipsis; // Show "..." for overflow

// No shadow (default)
textElement.Text.TextShadow = new TextShadow(StyleKeyword.Null);

// Simple shadow
textElement.Text.TextShadow = new TextShadow
{
    color = new Color(0, 0, 0, 0.5f),
    offset = new Vector2(2, 2),
    blurRadius = 0f
};

// Soft shadow
textElement.Text.TextShadow = new TextShadow
{
    color = Color.black,
    offset = new Vector2(3, 3),
    blurRadius = 5f
};

// Colored glow
textElement.Text.TextShadow = new TextShadow
{
    color = Color.cyan,
    offset = new Vector2(0, 0),
    blurRadius = 10f
};
```

</details>

<details>
<summary>Extensions</summary>

```csharp
// Basic styling
textElement.WithFont(Color.white, 32, FontType.RobotoBold);
// Same as above
textElement.WithTextColor(Color.white)
    .WithFontSize(32)
    .WithFont(FontType.RobotoBold);

// Alignment
textElement.WithTextAlign(TextAnchor.MiddleCenter);
textElement.WithTextAlign(TextAnchor.UpperLeft);

// Spacing
textElement.WithLetterSpacing(2);
textElement.WithWordSpacing(5);
textElement.WithParagraphSpacing(10);

// Outline effect
textElement.WithOutline(2, Color.black);
// Same as above
textElement.WithOutlineWidth(2).WithOutlineColor(Color.black);

// Text wrapping
textElement.WithTextWrap(WhiteSpace.Normal); // Wrap text
textElement.WithTextWrap(WhiteSpace.NoWrap); // Don't wrap

// Overflow
textElement.WithTextOverflow(TextOverflow.Ellipsis); // Show "..." for overflow

// Simple shadow
textElement.WithTextShadow(new Color(0, 0, 0, 0.5f), new Vector(2, 2), 0);

// Soft shadow
textElement.WithTextShadow(Color.black, new Vector2(3, 3), 5f);

// Colored glow
textElement.WithTextShadow(Color.cyan, new Vector2(0, 0), 10f);
```

</details>

<details>
<summary>Visual Guide</summary>

![Text](Images/text-layout.png)

</details>

---

# Available Fonts (`FontType`)

DisplayKit includes these font options:

## Default Fonts

| Font             | Description              |
|------------------|--------------------------|
| `Default`        | Default/NotInter Regular |
| `LiberationSans` | Liberation Sans          |

## Roboto

| Font                 | Description          |
|----------------------|----------------------|
| `RobotoRegular`      | Roboto Regular       |
| `RobotoItalic`       | Roboto Italic        |
| `RobotoBold`         | Roboto Bold          |
| `RobotoBoldItalic`   | Roboto Bold Italic   |
| `RobotoLight`        | Roboto Light         |
| `RobotoLightItalic`  | Roboto Light Italic  |
| `RobotoMedium`       | Roboto Medium        |
| `RobotoMediumItalic` | Roboto Medium Italic |
| `RobotoThin`         | Roboto Thin          |
| `RobotoThinItalic`   | Roboto Thin Italic   |

## Roboto Mono

| Font                     | Description               |
|--------------------------|---------------------------|
| `RobotoMonoRegular`      | Roboto Mono Regular       |
| `RobotoMonoItalic`       | Roboto Mono Italic        |
| `RobotoMonoBold`         | Roboto Mono Bold          |
| `RobotoMonoBoldItalic`   | Roboto Mono Bold Italic   |
| `RobotoMonoLight`        | Roboto Mono Light         |
| `RobotoMonoLightItalic`  | Roboto Mono Light Italic  |
| `RobotoMonoMedium`       | Roboto Mono Medium        |
| `RobotoMonoMediumItalic` | Roboto Mono Medium Italic |
| `RobotoMonoThin`         | Roboto Mono Thin          |
| `RobotoMonoThinItalic`   | Roboto Mono Thin Italic   |

```csharp
// Usage
textElement.Text.Font = FontType.RobotoBold;
textElement.Text.Font = FontType.RobotoMonoRegular;
textElement.WithFont(FontType.RobotoThinItalic);
```

---

# Next Steps

- [Element Reference](DisplayKit-ElementReference) - Element API documentation
- [Examples](DisplayKit-Examples) - See styling in action
