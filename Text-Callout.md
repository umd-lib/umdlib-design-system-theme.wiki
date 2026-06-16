## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=670-6305&t=A92PdAcQLBUZdrus-1)

## Introduction

The text callout component is used to visually highlight a short piece of text, such as a key statistic, a brief statement, or an important point. It draws the reader's attention to content that stands apart from standard body text.

## Component Structure

### Props

<table>
  <thead>
    <tr>
      <th>Field</th>
      <th>Data Type</th>
      <th>Requirement</th>
      <th>Description</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Component ID</td>
      <td>String</td>
      <td>Optional</td>
      <td>An ID for the component, useful for in-page anchor linking.</td>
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
      <td>Text Callout Text</td>
      <td>WYSIWYG</td>
      <td>Required</td>
      <td>The highlighted text content.</td>
      <td>Keep content concise. This component is intended for short, impactful statements rather than full paragraphs.</td>
    </tr>
  </tbody>
</table>
