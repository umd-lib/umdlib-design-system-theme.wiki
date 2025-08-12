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
  <tr>
    <td>Field</td>
    <td>Requirement</td>
    <td>Description</td>
    <td>Note</td>
  </tr>
  <tr>
    <td>Icon Name</td>
    <td>Optional</td>
    <td>Icon for the Icon variant.</td>
    <td>
      Name of the icon to display in the card (only for the Icon variant).
      Please refer to the Lucide icons documentation for available icons.
    </td>
  </tr>
</table>

### Slots

<table>
  <tr>
    <td>Field</td>
    <td>Type</td>
    <td>Requirement</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Card Image</td>
    <td>Media Image URL</td>
    <td>Optional</td>
    <td>It defaults to a 3:2 aspect ratio and uses object-fit: cover for proper display.</td>
  </tr>
  <tr>
    <td>Card Image Alt Text</td>
    <td>String</td>
    <td>Conditional</td>
    <td>Required if the Card Image is used.</td>
  </tr>
  <tr>
    <td>Eyebrow Text</td>
    <td>String</td>
    <td>Optional</td>
    <td>
      The eyebrow text can be used to provide a category or short description.
      It is recommended to limit it to 30 characters.
    </td>
  </tr>
  <tr>
    <td>Card Title</td>
    <td>String</td>
    <td>Required</td>
    <td>
      It is recommended to limit it to 100 characters for optimal display.
    </td>
  </tr>
  <tr>
    <td>Card URL</td>
    <td>String</td>
    <td>Required</td>
    <td>This is the main link the card uses for the card title.</td>
  </tr>
  <tr>
    <td>Date</td>
    <td>Date</td>
    <td>Optional</td>
    <td>
      This is used to show the date information. The format should be "July 4,
      2025".
    </td>
  </tr>
  <tr>
    <td>Description</td>
    <td>WYSIWYG</td>
    <td>Optional</td>
    <td>
      The WYSIWYG editor is used for the description field and should use plain
      text format. Avoid adding links or anything other than pure text.
    </td>
  </tr>
  <tr>
    <td>Link Text</td>
    <td>String</td>
    <td>Conditional</td>
    <td>Text for the emphasized link. Only available for the Standard and Overlay variants; required if Link
      URL is used.</td>
  </tr>
  <tr>
    <td>Link URL</td>
    <td>String</td>
    <td>Conditional</td>
    <td>Link for the emphasized link. Only available for the Standard and Overlay variants; required if Link
      Text is used.</td>
  </tr>
</table>

## Embedded Components

### [Component] UMD Lib Emphasized Link

The UMD Lib Emphasized Link is used to add the link information in the Card. It follows all constraints and styles defined in the UMD Lib Emphasized Link.
