## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=290-2&t=PoONrzV1Xrmo68h5-1)

## Introduction

The image component is used by content editors to embed images into their content in the layout builder. It provides a consistent way to display images across the Libraries site, ensuring that they adhere to the design system's standards for spacing, alignment, and aspect ratio.

Images should not be embedded directly into the content using the WYSIWYG editor. Instead, they should be added as separate components in the layout builder to maintain consistency and allow for better control over the image's display properties.

## Component Structure

### Variants

There are five variants, with the main difference being the aspect ratio of the image. The image will always take up the full width of the content area, and the height will adjust based on the selected aspect ratio.
The default variant is **Freeform**, which is based on the image's original aspect ratio. The other variants are predefined aspect ratios that can be selected based on content needs.

#### 1. 1/1

Aspect ratio 1:1

#### 2. 4/3

Aspect ratio 4:3

#### 3. 3/2

Aspect ratio 3:2

#### 4. 16/9

Aspect ratio 16:9

#### 5. Freeform

Aspect ratio auto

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
      <td>Image Ratio</td>
      <td>String</td>
      <td>Required</td>
      <td>The aspect ratio of the image.</td>
      <td>Options: Freeform, 16/9, 3/2, 4/3, 1/1. Defaults to Freeform.</td>
    </tr>
    <tr>
      <td>Orientation</td>
      <td>String</td>
      <td>Optional</td>
      <td>The layout orientation of the image and its caption.</td>
      <td>Options: landscape, portrait. Defaults to landscape. Use portrait when the image is taller than it is wide and the caption should appear beside it.</td>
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
      <td>Image</td>
      <td>Media Image URL</td>
      <td>Required</td>
      <td>The image to display. Uses object-fit: cover, so the image is cropped to fill the selected aspect ratio.</td>
      <td></td>
    </tr>
    <tr>
      <td>Image Alt Text</td>
      <td>String</td>
      <td>Required</td>
      <td>Alt text for the image.</td>
      <td></td>
    </tr>
    <tr>
      <td>Image Caption</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>A caption displayed below the image. The alt text is not shown automatically — write a caption separately if needed.</td>
      <td>Use the text format: Basic HTML. Supports links, bold, and italic.</td>
    </tr>
  </tbody>
</table>
