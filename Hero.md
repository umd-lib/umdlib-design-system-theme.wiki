## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=63-368&t=96Ckyrp26tlf6vBJ-1)

## Introduction

This is the custom hero component for the Libraries. It updated the typography and layout spacing of the hero section to ensure consistency with the overall design system. It also removed the button functionality from the hero.

## Component Structure

The hero component consists of a content area and an optional image area. The content area includes eyebrow text, a hero title, and a description. The image area can display a relevant image that complements the content.

### Variants

There are two variants: Minimal and Overlay. Both can be used with or without an image. The content width automatically adjusts depending on whether an image is present.

#### 1. Minimal

The default variant of the hero component. It is designed to be simple and clean, focusing on the content, and can be used with or without an image.

#### 2. Overlay

This variant is useful for highlighting important content. It is recommended for landing pages or other key pages where you want to draw attention to a specific action.

### Props

<table>
  <tr>
    <td>Field</td>
    <td>Data Type</td>
    <td>Requirement</td>
    <td>Description</td>
    <td>Note</td>
  </tr>
  <tr>
    <td>Theme</td>
    <td>String</td>
    <td>Required</td>
    <td>Light or dark theme selection for the hero component</td>
    <td>Defaults to light</td>
  </tr>
</table>

### Slots

<table>
    <tr>
        <td>Field</td>
        <td>Data Type</td>
        <td>Requirement</td>
        <td>Description</td>
    </tr>
    <tr>
        <td>Eyebrow</td>
        <td>String</td>
        <td>Optional</td>
        <td>The eyebrow text can be used to provide a category or short description. It is recommended to limit to 30 characters.</td>
    </tr>
    <tr>
        <td>Hero Title</td>
        <td>String</td>
        <td>Required</td>
        <td>It is recommended to limit to 100 characters for optimal display.</td>
    </tr>
    <tr>
        <td>Hero Image</td>
        <td>Media Image URL</td>
        <td>Optional</td>
        <td>It defaults to a 16:9 aspect ratio and uses object-fit: cover for proper display</td>
    </tr>
    <tr>
        <td>Hero Image Alt Text</td>
        <td>String</td>
        <td>Conditional</td>
        <td> </td>
    </tr>
    <tr>
        <td>Hero Image Caption</td>
        <td>WYSIWYG</td>
        <td>Optional</td>
        <td>The WYSIWYG editor is used for the hero image caption field. Using text format: Basic HTML.</td>
    </tr>
    <tr>
        <td>Description</td>
        <td>WYSIWYG</td>
        <td>Optional</td>
        <td>The WYSIWYG editor is used for the description field.</td>
    </tr>
</table>

## Specifications

### Breakpoints

**1024px** - When the screen size is smaller than 1024 pixels, the image area appears above the content area.
