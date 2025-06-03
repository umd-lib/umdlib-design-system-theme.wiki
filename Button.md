## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=106-2&t=m3Pnqs5iEKG1hfgB-1)

## Introduction

The button component is a styled link that serves as a call-to-action (CTA) in various contexts, such as hero sections or component-level actions. It is designed to be visually distinct and easily recognizable, encouraging user interaction.

Buttons that trigger specific actions are not included in this component, as such use cases are uncommon in the Libraries' design system. For those scenarios, a different component or custom implementation may be required.

## Component Structure

### Variants

There are two variants: Primary and Secondary. Both function as styled links rather than traditional buttons. Disabled states are not supported.

#### 1. Primary

The default variant of the button component.

#### 2. Secondary

The Secondary variant is recommended for use alongside other content, such as a link below a title or description. It is designed to be less prominent than the Primary variant.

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
    <td>Required</td>
    <td>The text displayed on the button</td>
    <td>Recommended to keep under 50 characters</td>
  </tr>
  <tr>
    <td>Button URL</td>
    <td>Required</td>
    <td>The link for the button</td>
    <td></td>
  </tr>
</table>