## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=118-2&t=A92PdAcQLBUZdrus-1)

## Introduction

The quote component is used to highlight a notable quotation. It supports two display variants and can be styled in either a light or dark theme.

## Component Structure

### Variants

There are two variants: Feature and Simple.

#### 1. Feature

The default variant. A visually prominent display intended to draw attention to a key quote. Best used as a standalone section break or highlight within a page.

#### 2. Simple

A more minimal display suitable for embedding a quote alongside other content without drawing as much visual emphasis.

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
      <td>Options: feature, simple.</td>
    </tr>
    <tr>
      <td>Theme</td>
      <td>String</td>
      <td>Optional</td>
      <td>The color theme of the component.</td>
      <td>Options: light, dark. Defaults to dark.</td>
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
      <td>Quote Text</td>
      <td>WYSIWYG</td>
      <td>Required</td>
      <td>The body of the quote.</td>
      <td>Use plain text format. Quotation marks are added automatically by the component styling.</td>
    </tr>
    <tr>
      <td>Author Name</td>
      <td>String</td>
      <td>Optional</td>
      <td>The name of the person being quoted.</td>
      <td></td>
    </tr>
    <tr>
      <td>Author Title</td>
      <td>String</td>
      <td>Optional</td>
      <td>The title or role of the person being quoted.</td>
      <td></td>
    </tr>
  </tbody>
</table>
