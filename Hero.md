## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=63-368&t=96Ckyrp26tlf6vBJ-1)

## Introduction

This is the custom hero component for the Libraries. It updates the typography and layout spacing of the hero section to ensure consistency with the overall design system.

## Component Structure

The hero component consists of a content area and an optional image area. The content area includes eyebrow text, a hero title, a description, and a button. The image area can display a relevant image that complements the content.

### Variants

There are two variants: Minimal and Overlay. Both can be used with or without an image. The content width automatically adjusts depending on whether an image is present.

#### 1. Minimal

The default variant of the hero component. It is designed to be simple and clean, focusing on the content without additional elements such as an image or overlay.

#### 2. Overlay

This variant provides a button in the hero section, which can be used to link to a specific page or action. It is useful for highlighting important content or calls to action. It is recommended for landing pages or other key pages where you want to draw attention to a specific action.

### Props

<table>
  <tr>
    <td>Field</td>
    <td>Requirement</td>
    <td>Description</td>
    <td>Note</td>
  </tr>
  <tr>
    <td>Theme</td>
    <td>Required</td>
    <td>Light or dark theme selection for the hero component</td>
    <td>Defaults to light</td>
  </tr>
  <tr>
    <td>Hero Image</td>
    <td>Optional</td>
    <td>Content image</td>
    <td>16:9 aspect ratio, object-fit: cover</td>
  </tr>
  <tr>
    <td>Hero Image Alt</td>
    <td>Conditional</td>
    <td>Alt text for the hero image</td>
    <td>Required when Hero Image is used</td>
  </tr>
  <tr>
    <td>Eyebrow Text</td>
    <td>Optional</td>
    <td>Category or short description</td>
    <td>30 characters max</td>
  </tr>
  <tr>
    <td>Hero Title</td>
    <td>Required</td>
    <td>Hero title</td>
    <td>100 characters max</td>
  </tr>
  <tr>
    <td>Button Text</td>
    <td>Conditional</td>
    <td>Text for the CTA button</td>
    <td>
      Only available for the Overlay variant; required if Button URL is used.
    </td>
  </tr>
  <tr>
    <td>Button URL</td>
    <td>Conditional</td>
    <td>Link for the CTA button</td>
    <td>
      Only available for the Overlay variant; required if Button Text is used.
    </td>
  </tr>
</table>

### Slots

#### Hero Image Caption Text (WYSIWYG)

The WYSIWYG editor is used for the hero image caption field. Using text format: Basic HTML.

#### Description (WYSIWYG)

The WYSIWYG editor is used for the description field.

## Embedded Components

### [Component] UMD Lib Button

The UMD Lib Button (Primary variant) is used for the CTA button in the hero section when the Overlay variant is selected. It follows all constraints and styles defined in the UMD Lib Button component.

## Specifications

### Breakpoints

**1024px**: At this breakpoint, the image area appears above the content area on small screens.
