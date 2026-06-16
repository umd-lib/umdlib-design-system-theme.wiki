## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=117-2&t=A92PdAcQLBUZdrus-1)

## Introduction

The table component provides a structured way to display tabular data. It is built using three nested components — **Table**, **Table Row**, and **Table Cell** — which map to the standard HTML `<table>`, `<tr>`, and `<td>`/`<th>` elements.

Use tables only for data that has a meaningful relationship between rows and columns. Avoid using tables for layout purposes.

## Component Structure

### Table (Parent)

#### Props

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
      <td>Table Caption</td>
      <td>String</td>
      <td>Optional</td>
      <td>A caption that describes the table's content. Recommended for accessibility.</td>
    </tr>
    <tr>
      <td>Table Header</td>
      <td>UMD Lib Table Row component(s)</td>
      <td>Optional</td>
      <td>The header row(s) of the table. Use Table Row components containing Table Cell components with the Header Cell option enabled.</td>
    </tr>
    <tr>
      <td>Table Content</td>
      <td>UMD Lib Table Row component(s)</td>
      <td>Required</td>
      <td>The body rows of the table. Use Table Row components.</td>
    </tr>
    <tr>
      <td>Table Footer</td>
      <td>UMD Lib Table Row component(s)</td>
      <td>Optional</td>
      <td>The footer row(s) of the table. Use Table Row components.</td>
    </tr>
  </tbody>
</table>

### Table Row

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
      <td>Table Content</td>
      <td>UMD Lib Table Cell component(s)</td>
      <td>Required</td>
      <td>Place Table Cell components here to build each column in the row.</td>
    </tr>
  </tbody>
</table>

### Table Cell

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
      <td>Header Cell</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>If enabled, renders the cell as a <code>&lt;th&gt;</code> element instead of <code>&lt;td&gt;</code>.</td>
      <td>Enable this for all cells in the Table Header slot.</td>
    </tr>
    <tr>
      <td>Column Span</td>
      <td>String</td>
      <td>Optional</td>
      <td>The number of columns this cell should span.</td>
      <td></td>
    </tr>
    <tr>
      <td>Row Span</td>
      <td>String</td>
      <td>Optional</td>
      <td>The number of rows this cell should span.</td>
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
      <td>Cell Content</td>
      <td>WYSIWYG</td>
      <td>Required</td>
      <td>The content of the table cell.</td>
    </tr>
  </tbody>
</table>
