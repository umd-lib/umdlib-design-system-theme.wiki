## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=128-44&t=A92PdAcQLBUZdrus-1)

## Introduction

The tab component organizes content into multiple panels, with only one panel visible at a time. It is useful for presenting grouped content where switching between views is more appropriate than scrolling.

## Component Structure

The tab interface is composed of three components: the **Tab** (parent container), the **Tab Trigger** (the clickable tab buttons), and the **Tab Content** (the panels). Triggers and content panels are linked by a shared **Tab Value**.

### Tab (Parent Container)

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
      <td>Default Tab</td>
      <td>String</td>
      <td>Optional</td>
      <td>The Tab Value of the tab that should be active when the page loads.</td>
      <td>If not set, the first tab is active by default.</td>
    </tr>
    <tr>
      <td>Unique ID</td>
      <td>String</td>
      <td>Optional</td>
      <td>A unique identifier for this tab group. Useful when multiple tab groups exist on the same page.</td>
      <td></td>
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
      <td>Accessible Tab Label</td>
      <td>String</td>
      <td>Optional</td>
      <td>A visually hidden label for the entire tab interface, read by screen readers. Recommended when multiple tab groups are on the same page.</td>
    </tr>
    <tr>
      <td>Tab Triggers</td>
      <td>UMD Lib Tab Trigger component(s)</td>
      <td>Required</td>
      <td>Place Tab Trigger components here, one for each tab.</td>
    </tr>
    <tr>
      <td>Tab Content</td>
      <td>UMD Lib Tab Content component(s)</td>
      <td>Required</td>
      <td>Place Tab Content components here, one for each tab.</td>
    </tr>
  </tbody>
</table>

### Tab Trigger

One Tab Trigger component is needed for each tab.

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
      <td>Tab Value</td>
      <td>String</td>
      <td>Required</td>
      <td>A unique identifier that links this trigger to its corresponding Tab Content panel.</td>
      <td>Must match the Tab Value set on the corresponding Tab Content component.</td>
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
      <td>Tab Label</td>
      <td>String</td>
      <td>Required</td>
      <td>The label displayed on the tab button.</td>
    </tr>
  </tbody>
</table>

### Tab Content

One Tab Content component is needed for each tab.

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
      <td>Tab Value</td>
      <td>String</td>
      <td>Required</td>
      <td>A unique identifier that links this content panel to its corresponding Tab Trigger.</td>
      <td>Must match the Tab Value set on the corresponding Tab Trigger component.</td>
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
      <td>Body</td>
      <td>UMD Lib Text or Component</td>
      <td>Required</td>
      <td>The content displayed in this tab panel. Use the Text component or other appropriate components.</td>
    </tr>
  </tbody>
</table>

## Setup Example

To create a two-tab interface:

1. Add a **Tab** component as the parent.
2. Inside the **Tab Triggers** slot, add two **Tab Trigger** components with Tab Values `tab-1` and `tab-2`.
3. Inside the **Tab Content** slot, add two **Tab Content** components with matching Tab Values `tab-1` and `tab-2`.
4. Optionally set `Default Tab` to `tab-1` on the parent to open the first tab by default.
