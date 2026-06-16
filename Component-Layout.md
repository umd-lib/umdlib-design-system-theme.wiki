## Introduction

The component layout is used to arrange multiple components side by side in a column grid within the content area. It supports 1 to 4 equal-width columns and is intended for use inside the Layout Builder.

This is different from the Layout Builder _section_ options (such as the UMD Libraries Layout section). The Component Layout is a component placed inside a section to arrange its child components into columns.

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
      <td>Columns</td>
      <td>String</td>
      <td>Optional</td>
      <td>The number of equal-width columns to display.</td>
      <td>Options: 1, 2, 3, 4.</td>
    </tr>
    <tr>
      <td>Homepage News</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Marks this layout as the homepage news section, which applies a specialized arrangement for that context.</td>
      <td>Defaults to false. Leave unchecked for standard column layouts.</td>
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Components</td>
      <td>Components</td>
      <td>Required</td>
      <td>The components to arrange in the column grid. Each top-level component placed here becomes one column item.</td>
    </tr>
  </tbody>
</table>

## Usage Notes

- Use 2 or 3 columns for Card components to create a card grid.
- Avoid placing overly wide components (such as Table or Hero) inside a multi-column layout.
- On small screens, columns stack vertically.
