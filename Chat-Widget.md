## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=285-2&t=A92PdAcQLBUZdrus-1)

## Introduction

The chat widget component embeds a live chat interface into the page. By default, it loads the UMD Libraries' standard chat widget. A custom URL can be provided to use an alternative chat service.

It should be placed in the Header region via Drupal Block Layout, positioned after the Navigation component.

For placement guidance, see [[Base Layout (Drupal Block Layout)]].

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
      <td>Chat Widget URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>The URL of the chat widget to embed.</td>
      <td>If left empty, the UMD Libraries default chat widget is used.</td>
    </tr>
  </tbody>
</table>
