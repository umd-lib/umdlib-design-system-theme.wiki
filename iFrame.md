## Introduction

The iFrame component is used to embed external content such as maps, forms, or media players into a page. It provides consistent aspect ratio control to ensure the embedded content displays responsively across screen sizes.

## Component Structure

### Variants

There are five variants based on aspect ratio.

#### 1. 1/1

Aspect ratio 1:1

#### 2. 4/3

Aspect ratio 4:3

#### 3. 3/2

Aspect ratio 3:2

#### 4. 16/9

Aspect ratio 16:9. This is the default.

#### 5. Freeform

Uses the iframe's natural height with no enforced ratio.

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
      <td>iFrame Ratio</td>
      <td>String</td>
      <td>Required</td>
      <td>The aspect ratio of the embedded frame.</td>
      <td>Options: 16/9, 3/2, 4/3, 1/1, Freeform. Defaults to 16/9.</td>
    </tr>
    <tr>
      <td>iFrame Fullscreen Option</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Whether to allow the embedded content to be viewed in fullscreen mode.</td>
      <td>Defaults to true.</td>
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
      <td>iFrame Title</td>
      <td>String</td>
      <td>Required</td>
      <td>An accessible title for the embedded frame, read by screen readers.</td>
      <td>Describe the content of the embedded frame (e.g., "Campus map", "Contact form").</td>
    </tr>
    <tr>
      <td>iFrame URL</td>
      <td>String</td>
      <td>Required</td>
      <td>The URL of the content to embed.</td>
      <td>Ensure the source allows embedding via iframe.</td>
    </tr>
  </tbody>
</table>
