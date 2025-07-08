## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=132-44&t=mUpcS4JYRvb5UitI-1)

## Introduction

This is the custom alert component for the Libraries. It updates the typography and layout spacing to ensure consistency with the overall design system.

## Component Structure

The alert component consists of a title, an optional description, and an optional call-to-action (CTA) button. It is designed to provide important information or announcements to users in a clear and visually appealing manner.

### Variants

There are two variants: In-Page Alert and Site-Wide Alert.

#### 1. In-Page Alert

This is the default variant of the alert component. It is designed for use at the page level, typically at the top of the page under the hero section or the page title, to provide important information or announcements related to that page.

#### 2. Site-Wide Alert

This variant is used for site-wide announcements or alerts that need to be displayed prominently across multiple pages. It is typically placed at the top of the page, above the hero section and below the navigation, to ensure visibility.
This variant provides button functionality for linking to a specific page, as well as a button to close the alert.

### Props

<table>
  <tr>
    <td>Field</td>
    <td>Requirement</td>
    <td>Description</td>
    <td>Note</td>
  </tr>
  <tr>
    <td>Button Text</td>
    <td>Conditional</td>
    <td>Text for the CTA button</td>
    <td></td>
  </tr>
  <tr>
    <td>Button URL</td>
    <td>Conditional</td>
    <td>Link for the CTA button</td>
    <td></td>
  </tr>
</table>

### Slots

<table>
  <tr>
    <td>Field</td>
    <td>Type</td>
    <td>Requirement</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Alert Title</td>
    <td>String</td>
    <td>Required</td>
    <td>
      It is recommended to limit it to 100 characters for optimal display.
    </td>
  </tr>
  <tr>
    <td>Alert Description</td>
    <td>WYSIWYG</td>
    <td>Optional</td>
    <td>
      The WYSIWYG editor is used for the description field.
    </td>
  </tr>
</table>

## Embedded Components

### [Component] UMD Lib Button

The UMD Lib Button (Primary variant) is used for the CTA button in the hero section when the Overlay variant is selected. It follows all constraints and styles defined in the UMD Lib Button component.
