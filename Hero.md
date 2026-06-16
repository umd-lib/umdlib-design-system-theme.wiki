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
      <td>Options: minimal, overlay. Defaults to minimal.</td>
    </tr>
    <tr>
      <td>Theme</td>
      <td>String</td>
      <td>Optional</td>
      <td>Light or dark theme selection for the hero component.</td>
      <td>Enter "light" or "dark". Defaults to light when not set.</td>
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
      <td>Eyebrow</td>
      <td>String</td>
      <td>Optional</td>
      <td>A short category or description displayed above the title.</td>
      <td>Recommended to limit to 30 characters.</td>
    </tr>
    <tr>
      <td>Hero Title</td>
      <td>String</td>
      <td>Required</td>
      <td>The main title of the hero.</td>
      <td>Recommended to limit to 100 characters for optimal display.</td>
    </tr>
    <tr>
      <td>Hero Image</td>
      <td>Media Image URL</td>
      <td>Optional</td>
      <td>An image displayed alongside the content.</td>
      <td>Defaults to a 16:9 aspect ratio and uses object-fit: cover for proper display.</td>
    </tr>
    <tr>
      <td>Hero Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the hero image.</td>
      <td>Required if Hero Image is used.</td>
    </tr>
    <tr>
      <td>Hero Image Caption</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>A caption displayed with the hero image.</td>
      <td>Use the text format: Basic HTML.</td>
    </tr>
    <tr>
      <td>Description</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>Supporting copy displayed below the hero title.</td>
      <td>Use the text format: Basic HTML.</td>
    </tr>
  </tbody>
</table>

## Specifications

### Breakpoints

**1024px** - When the screen size is smaller than 1024 pixels, the image area appears above the content area.
