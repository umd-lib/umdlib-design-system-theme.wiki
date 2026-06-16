## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=669-5977&t=A92PdAcQLBUZdrus-1)

## Introduction

The heading component is used to add section titles and page headings to the content area. It should be used instead of adding heading elements directly in the WYSIWYG editor, as it ensures consistent typography, spacing, and semantic structure across the site.

Only one H1 heading should exist per page. If a [[Hero]] is present, it typically serves as the page title and the Heading component should start at H2.

## Component Structure

### Variants

There are four variants corresponding to heading levels H1 through H4.

#### 1. H1

The top-level page heading. Use only once per page, and only when a Hero section is not present.

#### 2. H2

Major section heading. The most common heading level for content sections.

#### 3. H3

Sub-section heading. Use beneath an H2 to introduce a sub-topic.

#### 4. H4

Minor section heading. Use beneath an H3 for further subdivision.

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
      <td>The heading level to render.</td>
      <td>Options: h1, h2, h3, h4.</td>
    </tr>
    <tr>
      <td>Page Title</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Marks this heading as the page title.</td>
      <td>Only one page title should exist per page. Defaults to false.</td>
    </tr>
    <tr>
      <td>Top Margin</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Adds top margin above the heading.</td>
      <td>Defaults to true. Uncheck if the heading is the first item in the content area or appears directly below a breadcrumb.</td>
    </tr>
    <tr>
      <td>Screen Reader Only</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Whether this heading is only for screen readers. This will visually hide the heading but it will still be read by screen readers.</td>
      <td>Defaults to false. Only check this option when needed.</td>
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
      <td>The heading text.</td>
      <td></td>
    </tr>
    <tr>
      <td>Link URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>Makes the heading text a link.</td>
      <td></td>
    </tr>
    <tr>
      <td>Subtitle</td>
      <td>String</td>
      <td>Optional</td>
      <td>A subtitle displayed below the heading text.</td>
      <td></td>
    </tr>
    <tr>
      <td>Date</td>
      <td>Date</td>
      <td>Optional</td>
      <td>A date displayed with the heading, useful for article or event titles.</td>
      <td>Use the format "Month Date, Year" (e.g., "July 4, 2025").</td>
    </tr>
  </tbody>
</table>
