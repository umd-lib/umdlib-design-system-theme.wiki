## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=132-44&t=mUpcS4JYRvb5UitI-1)

## Introduction

This is the custom alert component for the Libraries. It updates the typography, layout spacing, and button to ensure consistency with the overall design system.

## Component Structure

The alert component consists of a title, an optional description, an optional emphasized link, and — on the Site-Wide variant — an optional image. It is designed to provide important information or announcements to users in a clear and visually appealing manner.

### Variants

There are two variants: In-Page Alert and Site-Wide Alert.

#### 1. In-Page Alert

This is the **default variant** of the alert component. It is designed for use at the page level, typically at the top of the page under the hero section or the page title, to provide important information or announcements related to that page.

#### 2. Site-Wide Alert

This variant is used for site-wide announcements or alerts that need to be displayed prominently across multiple pages. It is typically placed at the top of the page, above the hero section and below the navigation, to ensure visibility.
This variant provides link functionality for linking to a specific page, as well as a button to close the alert. It can optionally include an image, and supports a customization class for alternate styling (for example, an `information` style with a neutral gray background). Once dismissed, the alert stays hidden for 24 hours via a cookie.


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
      <td>The display variant of the component.</td>
      <td>Options: in_page, site_wide. Defaults to in_page.</td>
    </tr>
    <tr>
      <td>Heading Level</td>
      <td>String</td>
      <td>Optional</td>
      <td>The HTML heading level for the alert title.</td>
      <td>In-Page variant only. Options: h2–h6. Defaults to h2.</td>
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
      <td>Alert Title</td>
      <td>String</td>
      <td>Required</td>
      <td>The title of the alert.</td>
      <td>Recommended to limit to 100 characters for optimal display.</td>
    </tr>
    <tr>
      <td>Alert Description</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>Additional descriptive content for the alert.</td>
      <td></td>
    </tr>
    <tr>
      <td>Link Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Text for the emphasized link.</td>
      <td>Required if Link URL is used.</td>
    </tr>
    <tr>
      <td>Link URL</td>
      <td>String</td>
      <td>Conditional</td>
      <td>URL for the emphasized link.</td>
      <td>Required if Link Text is used.</td>
    </tr>
    <tr>
      <td>Alert Image</td>
      <td>Media Image URL</td>
      <td>Optional</td>
      <td>An image displayed alongside the alert content.</td>
      <td>Site-Wide variant only. Rendered at a 3:2 aspect ratio using object-fit: cover.</td>
    </tr>
    <tr>
      <td>Alert Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the alert image.</td>
      <td>Required if Alert Image is used. Site-Wide variant only.</td>
    </tr>
    <tr>
      <td>Site-Wide Alert Customization Class</td>
      <td>String</td>
      <td>Optional</td>
      <td>A custom CSS class added to the alert for alternate styling.</td>
      <td>Site-Wide variant only. For example, <code>information</code> renders a neutral gray background in place of the default Maryland yellow.</td>
    </tr>
  </tbody>
</table>

## Embedded Components

### [Component] UMD Lib Emphasized Link

The UMD Lib Emphasized Link is used to provide users with more information regarding the alert information. It follows all constraints and styles defined in the UMD Lib Emphasized Link component.
