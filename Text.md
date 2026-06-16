## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=289-317&t=A92PdAcQLBUZdrus-1)

## Introduction

The text component is used by content editors to embed text into their content in the layout builder. It provides a consistent way to display text across the Libraries site, ensuring that it adheres to the design system's standards for typography, spacing, and alignment.

This is for text content only, so basic HTML tags such as `<p>`, `<a>`, `<ul>`, `<ol>`, and `<li>` are used to format the text. The text component does not include any additional styling or layout properties beyond what is defined in the design system.

_Note: **Image**, **Quote**, and **Heading** should not be placed inside this text component; use the specific component for those purposes._

## Component Structure

### Slots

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
      <td>Body Text</td>
      <td>WYSIWYG</td>
      <td>Required</td>
      <td>
        This is the main text content of the component. The WYSIWYG editor is used
        for the body text field, allowing for rich text formatting. Use the text
        format: Basic HTML.
      </td>
    </tr>
  </tbody>
</table>
