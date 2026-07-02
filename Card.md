## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=105-2&t=mUpcS4JYRvb5UitI-1)

## Introduction

This is the custom card component for the Libraries. It updates the typography and layout spacing of the card to ensure consistency with the overall design system.

## Component Structure

The card component consists of a title, a card link, an optional eyebrow, an optional description, an optional image, optional date information, and an optional link. It is designed for use with the layout builder; therefore, it does not have any specific layout or outside padding.

### Variants

There are three variants: Standard, Overlay, and Icon.

#### 1. Standard

This is the default variant of the card component. It provides a card with complete information, but can still be used with or without an image.

#### 2. Overlay

This variant provides a relatively minimal card compared to the Standard variant, with only basic information. It should be used to present content without the need for an image.

#### 3. Icon

This variant provides a simple card with an icon of the user's choice. It is useful for quick identification of the content the card represents.

### Props

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Data Type</th>
      <th>Requirement</th>
      <th>Description</th>
      <th>Note</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Variant</td>
      <td>String</td>
      <td>Required</td>
      <td>The display variant of the component.</td>
      <td>Options: standard, overlay, icon. Defaults to standard.</td>
    </tr>
    <tr>
      <td>Heading Level</td>
      <td>String</td>
      <td>Required</td>
      <td>The HTML heading level for the card title.</td>
      <td>Options: h2–h6. Defaults to h3. Choose based on the heading hierarchy of the page.</td>
    </tr>
    <tr>
      <td>Icon Name <em>(Deprecated)</em></td>
      <td>String</td>
      <td>Deprecated</td>
      <td>The name of the icon to display in the card.</td>
      <td><strong>Deprecated.</strong> Use the <strong>Icon Name</strong> slot (<code>icon_slot</code>) instead. Only applies to the Icon variant.</td>
    </tr>
    <tr>
      <td>Card URL Optional</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Set to true to allow the card to render without a Card URL.</td>
      <td>By default, Card URL is required for all variants. Enable this to make it optional.</td>
    </tr>
    <tr>
      <td>Component ID</td>
      <td>String</td>
      <td>Optional</td>
      <td>An ID for the component, useful for in-page anchor linking.</td>
      <td></td>
    </tr>
  </tbody>
</table>

### Slots

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Data Type</th>
      <th>Requirement</th>
      <th>Description</th>
      <th>Note</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Card Image</td>
      <td>Media Image URL</td>
      <td>Optional</td>
      <td>It defaults to a 3:2 aspect ratio and uses object-fit: cover for proper display.</td>
      <td>Not available on the Icon variant.</td>
    </tr>
    <tr>
      <td>Card Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the card image.</td>
      <td>Required if Card Image is used.</td>
    </tr>
    <tr>
      <td>Eyebrow Text</td>
      <td>String</td>
      <td>Optional</td>
      <td>A short label displayed above the title, used for category or content type.</td>
      <td>Recommended to limit to 30 characters.</td>
    </tr>
    <tr>
      <td>Card Title</td>
      <td>String</td>
      <td>Required</td>
      <td>The title of the card.</td>
      <td>Recommended to limit to 100 characters for optimal display.</td>
    </tr>
    <tr>
      <td>Card URL</td>
      <td>String</td>
      <td>Required</td>
      <td>The main link used for the card title.</td>
      <td>Required unless the <strong>Card URL Optional</strong> prop is enabled.</td>
    </tr>
    <tr>
      <td>Date</td>
      <td>Date</td>
      <td>Optional</td>
      <td>The date associated with the card content.</td>
      <td>Use the format "Month Date, Year" (e.g., "July 4, 2025"). Not available on the Icon variant.</td>
    </tr>
    <tr>
      <td>Description</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>A brief description of the card content.</td>
      <td>Use plain text format. Avoid adding links or complex formatting. Not available on the Icon variant.</td>
    </tr>
    <tr>
      <td>Icon Name</td>
      <td>String (Lucide icon name)</td>
      <td>Optional</td>
      <td>The name of the icon to display in the card.</td>
      <td>Icon variant only. Defaults to <code>info</code> if not set. Refer to the <a href="https://lucide.dev/icons/">Lucide icons documentation</a> for available icon names. Replaces the deprecated <strong>Icon Name</strong> prop.</td>
    </tr>
  </tbody>
</table>

