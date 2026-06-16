## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=110-378&t=A92PdAcQLBUZdrus-1)

## Introduction

The accordion component allows content editors to organize content into collapsible sections. It is useful for presenting large amounts of related content in a compact, scannable format, allowing users to expand only the sections they are interested in.

## Component Structure

Each collapsible section is a single **UMD Lib Accordion** component. Place one or more Accordion components directly in your content, one after another, to form an accordion group.

> **Deprecated:** An older **Accordions** parent-wrapper component still exists for backward compatibility but is deprecated — do not use it for new content. Place individual Accordion components directly instead.

### Accordion

#### Props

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
      <td>The HTML heading level for the accordion item title.</td>
      <td>Options: h2–h6. Defaults to h3. Choose based on the heading hierarchy of the page.</td>
    </tr>
    <tr>
      <td>Default Open</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>If enabled, the accordion item is expanded when the page loads.</td>
      <td>Only one item should be set to default open per accordion group.</td>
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

#### Slots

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
      <td>Accordion Item Title</td>
      <td>String</td>
      <td>Required</td>
      <td>The title displayed on the accordion trigger button.</td>
    </tr>
    <tr>
      <td>Body</td>
      <td>UMD Lib Text or Component</td>
      <td>Required</td>
      <td>The content displayed when the accordion item is expanded. Use the Text component or other appropriate components.</td>
    </tr>
    <tr>
      <td>Link Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Text for an optional emphasized link at the bottom of the accordion item. Required if Link URL is used.</td>
    </tr>
    <tr>
      <td>Link URL</td>
      <td>String</td>
      <td>Conditional</td>
      <td>URL for the optional emphasized link. Required if Link Text is used.</td>
    </tr>
  </tbody>
</table>

## Embedded Components

### [Component] UMD Lib Emphasized Link

If a Link Text and Link URL are provided, the Accordion Child renders an Emphasized Link at the bottom of its content area.
