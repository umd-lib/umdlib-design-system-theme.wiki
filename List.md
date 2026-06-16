## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=112-719&t=A92PdAcQLBUZdrus-1)

## Introduction

The list component is used to display a collection of items in a vertical list format. It is well-suited for news listings, blog posts, or other content where items are displayed one after another with an image, date, and brief description.

## Component Structure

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
      <td>Eyebrow Text</td>
      <td>String</td>
      <td>Optional</td>
      <td>A short label displayed above the title, used for category or content type.</td>
      <td>Recommended to limit to 30 characters.</td>
    </tr>
    <tr>
      <td>List Title</td>
      <td>String</td>
      <td>Required</td>
      <td>The title of the list item.</td>
      <td>Recommended to limit to 100 characters for optimal display.</td>
    </tr>
    <tr>
      <td>List URL</td>
      <td>String</td>
      <td>Required</td>
      <td>The link for the list item title.</td>
      <td></td>
    </tr>
    <tr>
      <td>List Description</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>A brief description of the list item.</td>
      <td>Use plain text format. Avoid adding links or complex formatting.</td>
    </tr>
    <tr>
      <td>Date</td>
      <td>Date</td>
      <td>Optional</td>
      <td>The date associated with the list item.</td>
      <td>Use the format "Month Date, Year" (e.g., "July 4, 2025").</td>
    </tr>
    <tr>
      <td>List Image</td>
      <td>Media Image URL</td>
      <td>Optional</td>
      <td>A thumbnail image for the list item.</td>
      <td></td>
    </tr>
    <tr>
      <td>List Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the list item image.</td>
      <td>Required if List Image is used.</td>
    </tr>
  </tbody>
</table>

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
      <td>Heading Level</td>
      <td>String</td>
      <td>Required</td>
      <td>The HTML heading level for the list item title.</td>
      <td>Options: h2–h6. Defaults to h2. Choose based on the heading hierarchy of the page.</td>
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
