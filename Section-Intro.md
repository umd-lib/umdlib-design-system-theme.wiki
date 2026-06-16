## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=287-2&t=A92PdAcQLBUZdrus-1)

## Introduction

The section intro component is used to introduce a content section with a heading and an optional link. It is typically placed before a group of related components (such as a row of cards or a list) to provide context and a "see all" style link.

## Component Structure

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
      <td>The HTML heading level for the section heading.</td>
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
      <td>Heading Text</td>
      <td>String</td>
      <td>Required</td>
      <td>The section heading text.</td>
      <td></td>
    </tr>
    <tr>
      <td>Link Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>The text for an optional link displayed alongside the heading.</td>
      <td>Required if Link URL is used. Typically used for "See all" or "View more" links.</td>
    </tr>
    <tr>
      <td>Link URL</td>
      <td>String</td>
      <td>Conditional</td>
      <td>The URL for the optional link.</td>
      <td>Required if Link Text is used.</td>
    </tr>
  </tbody>
</table>
