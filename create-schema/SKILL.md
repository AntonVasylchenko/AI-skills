---

name: create-schema
description: >
  Creates exactly one new Shopify section file with a top-level Liquid settings
  block, mandatory spacing CSS custom properties, and a valid Shopify section
  schema based on a provided Figma design, screenshot, or specification.
  This skill is creation-only. It must never modify, overwrite, rename, move,
  or delete any existing project file.
------------------------------------

# Create Shopify Section Schema

## Purpose

Create exactly one new Shopify section file based on a provided Figma design,
Figma URL, screenshot, or specification.

The skill is responsible only for:

1. Creating one new file in the Shopify project’s `sections` directory.
2. Adding one top-level `{% liquid %}` block.
3. Assigning section-level settings to Liquid variables.
4. Creating one `capture inline_styles` block containing only the four mandatory
   section spacing CSS custom properties.
5. Creating one valid Shopify `{% schema %}` block.

The skill must not generate section HTML, CSS selectors, stylesheets,
JavaScript, or rendering markup.

## Creation-only scope

This skill may create exactly one new Shopify section file:

```text
sections/<new-section-name>.liquid
```

The target file must not already exist.

This skill must never:

* Modify an existing section.
* Overwrite an existing file.
* Rename an existing file.
* Move an existing file.
* Delete an existing file.
* Merge generated code into an existing file.
* Apply formatting changes to existing files.
* Update project configuration.
* Update JSON templates.
* Update snippets.
* Update assets.
* Update locale files.
* Update documentation.
* Update build files.
* Update skill assets.

Before creating the section:

1. Resolve the requested target file path.
2. Confirm that the path is inside the project’s `sections` directory.
3. Confirm that the target filename ends with `.liquid`.
4. Confirm that the target file does not already exist.
5. Stop without making changes when the file already exists.

When the target file already exists:

* Do not overwrite it.
* Do not modify it.
* Do not create a backup automatically.
* Do not create a numbered copy automatically.
* Report that a new unique filename is required.

## Existing project files are read-only

All existing project files must be treated as read-only.

The skill may inspect existing project files only to understand:

* Project naming conventions.
* Existing section naming conventions.
* Schema organization conventions.
* Block naming conventions.
* CSS custom property naming conventions.
* Translation conventions.
* Common setting patterns.

Inspection never grants permission to modify a file.

Do not modify any existing:

* Section
* Snippet
* Asset
* Template
* Layout
* Config file
* Locale file
* JSON template
* CSS file
* JavaScript file
* Liquid file
* Documentation file
* Build configuration
* Skill file
* Skill asset

Do not use project-wide search-and-replace operations.

Do not add the new section to an existing JSON template.

Do not reference the new section from another existing file.

The only allowed write operation is creating one new file inside the Shopify
project’s `sections` directory.

## Skill asset location

The reference templates belong to the skill itself.

They are stored inside the current skill directory:

```text
assets/section-template.liquid
assets/section-template-with-blocks.liquid
```

Treat these paths as relative to the root directory of the current skill.

These files are not part of the Shopify project.

Do not search for them inside the project repository.

Do not:

* Create these templates inside the Shopify project.
* Copy these templates into the project’s `assets` directory.
* Modify the templates while creating a project section.
* Treat the templates as Shopify theme assets.
* Reference the templates from Shopify Liquid.
* Use `render`, `include`, `asset_url`, or `stylesheet_tag` with these files.
* Create generated project code inside the skill directory.

The skill assets are instruction resources used only as structural references.

## Task

1. Inspect the provided Figma design, Figma URL, screenshot, or specification.
2. Read `assets/section-template.liquid` from the current skill directory.
3. When the design contains repeatable content, also read
   `assets/section-template-with-blocks.liquid`.
4. Inspect existing project files only when necessary to understand project
   conventions.
5. Identify merchant-editable content and behavior.
6. Determine which values should be section settings.
7. Determine which repeatable elements should be blocks.
8. Confirm that the requested section file does not already exist.
9. Create exactly one new section file.
10. Add one top-level `{% liquid %}` block.
11. Assign every non-structural section setting to a Liquid variable.
12. Add the four mandatory spacing assignments.
13. Add one `capture inline_styles` block.
14. Add exactly four mandatory spacing CSS custom properties to the capture.
15. Create one valid Shopify `{% schema %}` block.
16. Add a valid preset.
17. Do not modify any existing project file.
18. Do not generate HTML, CSS selectors, stylesheets, JavaScript, or rendering
    markup.

## Figma reference

Use the Figma URL, screenshot, or design specification provided in the task or
project documentation.

Inspect the relevant design and identify:

* Editable headings.
* Editable text.
* Editable rich text.
* Images.
* Mobile-specific images.
* Videos.
* Button labels.
* Links.
* Toggleable content.
* Layout variants.
* Content alignment options.
* Repeatable items.
* Maximum expected item counts.
* Desktop and mobile content differences.

Do not convert every visual design value into a Shopify setting.

Do not infer or create merchant-editable settings for:

* Colors.
* Gradients.
* Font sizes.
* Font weights.
* Line heights.
* Letter spacing.
* Gaps.
* Row gaps.
* Column gaps.
* Border widths.
* Border radii.
* Widths.
* Heights.
* Opacity.
* Decorative dimensions.
* Fixed Figma spacing values other than the four mandatory section paddings.

Fixed visual values must remain controlled by the project’s CSS and design
system.

If no Figma design, URL, screenshot, or specification is available, inspect
existing project conventions before making reasonable content-related
assumptions.

## Template usage

Use `assets/section-template.liquid` from the current skill directory as the
required structural reference.

When repeatable blocks are needed, also inspect:

```text
assets/section-template-with-blocks.liquid
```

The templates demonstrate:

* One `{% liquid %}` block at the top of the file.
* One assignment for every non-structural section setting.
* Four mandatory spacing assignments.
* One `capture inline_styles` block.
* Exactly four mandatory spacing CSS custom properties.
* One valid Shopify `{% schema %}` block.
* A valid preset.
* Block schema structure when repeatable content is needed.

When adapting a template:

* Replace placeholder content settings with settings required by the design.
* Remove unused placeholder settings.
* Remove unused placeholder assignments.
* Add blocks only when the design contains repeatable content.
* Keep the four mandatory spacing settings.
* Keep the four mandatory spacing assignments.
* Keep the four mandatory spacing CSS custom properties.
* Preserve project naming conventions.
* Do not copy placeholder style settings.
* Do not add color settings.
* Do not add font-size settings.
* Do not add gap settings.
* Do not add border-radius settings.
* Do not add decorative style controls.

The templates are structural references only.

## Required file structure

The generated section file must contain only:

1. One `{% liquid %}` block.
2. One `{% schema %}` block.

Required structure:

```liquid
{% liquid
  assign heading = section.settings.heading
  assign description = section.settings.description
  assign padding_top = section.settings.padding_top
  assign padding_bottom = section.settings.padding_bottom
  assign padding_top_mobile = section.settings.padding_top_mobile
  assign padding_bottom_mobile = section.settings.padding_bottom_mobile

  capture inline_styles
    echo '--padding-top: [value]px;' | replace: '[value]', padding_top
    echo '--padding-bottom: [value]px;' | replace: '[value]', padding_bottom
    echo '--padding-top-mobile: [value]px;' | replace: '[value]', padding_top_mobile
    echo '--padding-bottom-mobile: [value]px;' | replace: '[value]', padding_bottom_mobile
  endcapture
%}

{% schema %}
{
  ...
}
{% endschema %}
```

Do not add content between the Liquid block and the schema block.

Do not generate:

* HTML markup.
* Section wrappers.
* Placeholder markup.
* Liquid output statements.
* Liquid rendering logic.
* Block loops.
* Snippet renders.
* `<style>` elements.
* CSS selectors.
* Stylesheet code.
* `{% stylesheet %}` blocks.
* JavaScript.
* `{% javascript %}` blocks.
* Comments.
* `style="{{ inline_styles }}"`.

## Liquid variable assignment rules

Every non-structural section setting must be assigned to a separate Liquid
variable inside the top `{% liquid %}` block.

Example:

```liquid
{% liquid
  assign eyebrow = section.settings.eyebrow
  assign heading = section.settings.heading
  assign description = section.settings.description
  assign desktop_image = section.settings.desktop_image
  assign mobile_image = section.settings.mobile_image
  assign button_label = section.settings.button_label
  assign button_url = section.settings.button_url
  assign show_button = section.settings.show_button
  assign content_alignment = section.settings.content_alignment
  assign padding_top = section.settings.padding_top
  assign padding_bottom = section.settings.padding_bottom
  assign padding_top_mobile = section.settings.padding_top_mobile
  assign padding_bottom_mobile = section.settings.padding_bottom_mobile

  capture inline_styles
    echo '--padding-top: [value]px;' | replace: '[value]', padding_top
    echo '--padding-bottom: [value]px;' | replace: '[value]', padding_bottom
    echo '--padding-top-mobile: [value]px;' | replace: '[value]', padding_top_mobile
    echo '--padding-bottom-mobile: [value]px;' | replace: '[value]', padding_bottom_mobile
  endcapture
%}
```

Rules:

* Use exactly one top-level `{% liquid %}` block.
* Variable names must exactly match their setting IDs.
* Use lowercase `snake_case`.
* Assign every section-level input setting.
* Do not create assignments for `header`.
* Do not create assignments for `paragraph`.
* Do not create top-level assignments for block settings.
* Do not create duplicate assignments.
* Keep assignments in the same logical order as the schema settings.
* Place the four mandatory spacing assignments at the end of the assignment
  list.
* Use the assigned variables inside `capture inline_styles`.
* Do not access `section.settings` inside the capture.
* Do not generate markup that outputs the variables.

## Block setting rules

Use blocks for repeatable content such as:

* Cards.
* Slides.
* Accordion items.
* Tabs.
* Testimonials.
* Logos.
* Feature items.
* Steps.
* Questions and answers.
* Navigation items.
* Repeated promotional items.

Each block must have:

* A descriptive `type`.
* A descriptive `name`.
* Relevant settings.
* A sensible `limit` when the design has a fixed maximum.

Block setting IDs only need to be unique inside their block scope.

Block settings must not be assigned globally at the top of the section.

Do not generate:

* A `for block in section.blocks` loop.
* Block HTML.
* Block rendering logic.
* Example block output.
* Top-level `assign` statements for `block.settings`.

The skill creates only the block schema definition.

## Inline styles rules

Use `capture inline_styles` only for the four mandatory section spacing
settings.

The capture must be inside the top `{% liquid %}` block.

There must be exactly one `capture inline_styles` block.

It must contain exactly these four declarations:

```liquid
capture inline_styles
  echo '--padding-top: [value]px;' | replace: '[value]', padding_top
  echo '--padding-bottom: [value]px;' | replace: '[value]', padding_bottom
  echo '--padding-top-mobile: [value]px;' | replace: '[value]', padding_top_mobile
  echo '--padding-bottom-mobile: [value]px;' | replace: '[value]', padding_bottom_mobile
endcapture
```

The only allowed CSS custom properties are:

* `--padding-top`
* `--padding-bottom`
* `--padding-top-mobile`
* `--padding-bottom-mobile`

Do not add any other value to `capture inline_styles`.

Do not generate CSS custom properties for:

* Colors.
* Background colors.
* Text colors.
* Heading colors.
* Border colors.
* Gradients.
* Font sizes.
* Font weights.
* Line heights.
* Letter spacing.
* Gaps.
* Row gaps.
* Column gaps.
* Border widths.
* Border radii.
* Widths.
* Heights.
* Opacity.
* Alignment.
* Layout choices.
* Content settings.
* Block settings.
* Any setting other than the four mandatory section padding settings.

Do not add conditional statements inside `capture inline_styles`.

Do not generate empty CSS custom properties.

Do not output `inline_styles` in markup.

## Mandatory spacing settings

Every generated section schema must contain these settings at the end of the
section-level `settings` array:

```json
{
  "type": "header",
  "content": "Section spacing"
},
{
  "type": "range",
  "id": "padding_top",
  "min": 0,
  "max": 100,
  "step": 1,
  "unit": "px",
  "label": "Padding top",
  "default": 0
},
{
  "type": "range",
  "id": "padding_bottom",
  "min": 0,
  "max": 100,
  "step": 1,
  "unit": "px",
  "label": "Padding bottom",
  "default": 0
},
{
  "type": "range",
  "id": "padding_top_mobile",
  "min": 0,
  "max": 100,
  "step": 1,
  "unit": "px",
  "label": "Padding top mobile",
  "default": 0
},
{
  "type": "range",
  "id": "padding_bottom_mobile",
  "min": 0,
  "max": 100,
  "step": 1,
  "unit": "px",
  "label": "Padding bottom mobile",
  "default": 0
}
```

The top Liquid block must contain:

```liquid
assign padding_top = section.settings.padding_top
assign padding_bottom = section.settings.padding_bottom
assign padding_top_mobile = section.settings.padding_top_mobile
assign padding_bottom_mobile = section.settings.padding_bottom_mobile
```

The `capture inline_styles` block must contain:

```liquid
echo '--padding-top: [value]px;' | replace: '[value]', padding_top
echo '--padding-bottom: [value]px;' | replace: '[value]', padding_bottom
echo '--padding-top-mobile: [value]px;' | replace: '[value]', padding_top_mobile
echo '--padding-bottom-mobile: [value]px;' | replace: '[value]', padding_bottom_mobile
```

These settings, assignments, and custom properties must each appear exactly
once.

## Allowed setting types

Choose Shopify setting types based on merchant-editable content and behavior.

Use:

* `text` for short plain text.
* `textarea` for longer plain text.
* `richtext` for formatted multi-line content.
* `inline_richtext` for short formatted content such as headings.
* `image_picker` for images.
* `video` for Shopify-hosted videos.
* `video_url` for supported external video URLs.
* `url` for links.
* `checkbox` for boolean behavior.
* `select` for predefined content or layout choices.
* `radio` for a small number of predefined choices.
* `product` for a product reference.
* `collection` for a collection reference.
* `article` for an article reference.
* `blog` for a blog reference.
* `page` for a page reference.
* `link_list` for navigation menus when appropriate.
* `range` only for the four mandatory spacing settings, unless another
  non-decorative numeric setting is explicitly required by the task.

Use blocks for repeatable content.

## Forbidden style settings

Do not create merchant-editable schema settings for:

* Colors.
* Background colors.
* Text colors.
* Heading colors.
* Border colors.
* Gradients.
* Font sizes.
* Font weights.
* Line heights.
* Letter spacing.
* Gaps.
* Row gaps.
* Column gaps.
* Border widths.
* Border radii.
* Widths.
* Heights.
* Opacity.
* Decorative transforms.
* Decorative offsets.
* Decorative spacing other than the four mandatory section paddings.

Do not use:

* `color`
* `color_background`
* `font_picker`
* `range` for font size
* `range` for gap
* `range` for row gap
* `range` for column gap
* `range` for border radius
* `range` for decorative dimensions

Do not translate fixed visual values from Figma into merchant-editable style
controls.

## Section settings versus blocks

Use section settings for values that appear once in the section:

* Eyebrow text.
* Main heading.
* Description.
* Section image.
* Desktop image.
* Mobile image.
* Primary button label.
* Primary button URL.
* Secondary button label.
* Secondary button URL.
* Show or hide controls.
* Layout variant.
* Content alignment.
* Media position.
* Section-level resource references.

Use blocks for repeatable items:

* Cards.
* Slides.
* Features.
* Testimonials.
* Logos.
* Tabs.
* Accordion items.
* Steps.
* Questions.
* Navigation links.

Do not create blocks for content that appears only once.

## Setting IDs and labels

Every setting must have a clear and descriptive label.

Setting IDs must:

* Use lowercase `snake_case`.
* Describe the content or behavior they control.
* Match the corresponding Liquid variable name.
* Follow the project’s naming conventions.

Good examples:

```text
eyebrow
heading
description
desktop_image
mobile_image
button_label
button_url
secondary_button_label
secondary_button_url
show_button
content_alignment
media_position
padding_top
padding_bottom
padding_top_mobile
padding_bottom_mobile
```

Avoid generic IDs:

```text
text_1
text_2
image_1
image_2
option
value
setting
item
content_1
```

## Setting organization

Group related settings with schema headers where useful.

Recommended section setting order:

1. Content
2. Media
3. Buttons and links
4. Layout and behavior
5. Section spacing

Do not add style-related groups such as:

* Colors
* Typography
* Gaps
* Borders
* Decorative styles

Do not overuse headers in small schemas.

Keep Liquid assignments in the same order as the corresponding section
settings.

## Section schema rules

The schema must be valid Shopify section schema JSON.

It must:

* Contain valid JSON.
* Contain no comments.
* Contain no trailing commas.
* Use supported Shopify setting types.
* Use unique setting IDs within each scope.
* Use unique block types.
* Use valid default values.
* Use valid range values.
* Use valid select and radio options.
* Include a valid preset.
* Include the four mandatory spacing settings.

Every `select` or `radio` setting must contain options with:

* `value`
* `label`

Example:

```json
{
  "type": "select",
  "id": "content_alignment",
  "label": "Content alignment",
  "options": [
    {
      "value": "left",
      "label": "Left"
    },
    {
      "value": "center",
      "label": "Center"
    },
    {
      "value": "right",
      "label": "Right"
    }
  ],
  "default": "left"
}
```

Every range default must be inside its configured range.

## Presets

Every new section must include a valid preset.

Example:

```json
"presets": [
  {
    "name": "Custom section"
  }
]
```

When blocks should appear by default, include them in the preset:

```json
"presets": [
  {
    "name": "Feature cards",
    "blocks": [
      {
        "type": "feature"
      },
      {
        "type": "feature"
      },
      {
        "type": "feature"
      }
    ]
  }
]
```

Use a descriptive preset name based on the section’s purpose.

Do not use placeholder names such as:

```text
Test
New section
Section 1
Untitled
```

## Target file safety

The target path must:

* Be inside the project’s `sections` directory.
* End with `.liquid`.
* Use a new filename.
* Not already exist.
* Not point to the skill directory.
* Not point to the project’s `assets` directory.
* Not contain path traversal.

Valid:

```text
sections/custom-promo-banner.liquid
sections/image-with-features.liquid
sections/testimonials-slider.liquid
```

Invalid:

```text
sections/main-product.liquid
snippets/custom-promo-banner.liquid
assets/custom-promo-banner.liquid
templates/custom-promo-banner.liquid
../sections/custom-promo-banner.liquid
```

A path is invalid when the file already exists.

## Failure behavior

If the requested task requires modifying any existing file:

* Do not make that modification.
* Do not partially modify the project.
* Create only the independent new section when possible.
* Otherwise stop and explain that the requested operation is outside this
  skill’s creation-only scope.

If the user requests an update to an existing section:

* Do not update it.
* Do not overwrite it.
* Explain that this skill only creates new section files.
* Require a new unique target filename.

If the task requires adding the section to a JSON template:

* Do not modify the JSON template.
* Create only the new section file.
* Report that template integration is outside this skill’s scope.

## Output restrictions

The generated file may contain only:

* One top `{% liquid %}` block.
* Section-level assignments.
* One `capture inline_styles` block.
* One `{% schema %}` block.

Do not generate:

* HTML.
* Liquid rendering markup.
* Section wrappers.
* Block loops.
* Output statements.
* CSS selectors.
* `<style>` tags.
* Stylesheets.
* JavaScript.
* Comments.
* Snippet calls.
* Asset references.
* Template integration.
* Explanatory text inside the file.
* `style="{{ inline_styles }}"`.

## Validation checklist

Before completing the task, verify that:

### File safety

* Exactly one new file was created.
* The new file is inside the project’s `sections` directory.
* The target file did not exist before creation.
* No existing file was modified.
* No existing file was overwritten.
* No existing file was renamed.
* No existing file was moved.
* No existing file was deleted.
* No JSON template was changed.
* No snippet was created or changed.
* No asset was created or changed.
* No locale file was created or changed.
* No skill file was changed.
* No skill asset was changed.

### Skill assets

* The base template was read from the current skill directory.
* The template was not searched for inside the Shopify project.
* The template was not copied into the Shopify project.
* The generated section was not created inside the skill directory.

### Liquid structure

* There is exactly one top-level `{% liquid %}` block.
* Every non-structural section setting has one matching assignment.
* Every variable name matches its setting ID.
* There are no assignments for `header`.
* There are no assignments for `paragraph`.
* There are no top-level assignments for block settings.
* There are no duplicate assignments.
* The spacing assignments appear at the end of the assignment list.

### Inline styles

* There is exactly one `capture inline_styles` block.
* The capture is inside the top Liquid block.
* The capture contains exactly four declarations.
* The capture contains only:

  * `--padding-top`
  * `--padding-bottom`
  * `--padding-top-mobile`
  * `--padding-bottom-mobile`
* No color is included in the capture.
* No font-size is included in the capture.
* No gap is included in the capture.
* No other CSS custom property is included.
* No conditional logic is included in the capture.
* No direct `section.settings` access appears inside the capture.

### Schema

* There is exactly one `{% schema %}` block.
* The schema contains valid JSON.
* There are no trailing commas.
* All setting types are supported by Shopify.
* Every setting ID is unique within its scope.
* Every block type is unique.
* Every select or radio option is valid.
* Every default value has the correct type.
* Every range default is inside its range.
* The four mandatory spacing settings are present exactly once.
* A valid preset is present.

### Forbidden settings

* The schema contains no color settings.
* The schema contains no gradient settings.
* The schema contains no font-size settings.
* The schema contains no font picker.
* The schema contains no gap settings.
* The schema contains no row-gap settings.
* The schema contains no column-gap settings.
* The schema contains no border-radius settings.
* The schema contains no decorative style controls.

### Output

* No HTML was generated.
* No CSS selector was generated.
* No `<style>` element was generated.
* No stylesheet was generated.
* No JavaScript was generated.
* No block loop was generated.
* No wrapper markup was generated.
* No `style="{{ inline_styles }}"` output was generated.
* No unrelated project file was touched.

## References

Use the official Shopify documentation:

* Shopify input settings:
  https://shopify.dev/docs/storefronts/themes/architecture/settings/input-settings

* Shopify section schema:
  https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema
