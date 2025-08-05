## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=546-1066&t=0S3afTJW7TUKi4Xw-1)

## Overview
The Emphasized Link is a link component designed for links that need to stand out to lead users to a related page. This is different from the inline link that appears within paragraph text.

## Usage
### When to Use
- For links that need to stand out for users to notice

### When NOT to Use
- Don't use the emphasized link directly in paragraphs; instead, use [[Link]], which is the default style for the `<a>` element

## Component Structure
### Slots
<table>
  <tr>
    <td>Field</td>
    <td>Requirement</td>
    <td>Data Type</td>
    <td>Description</td>
    <td>Note</td>
  </tr>
  <tr>
    <td>Link Text</td>
    <td>Required</td>
    <td>String</td>
    <td>The text displayed on the emphasized link</td>
    <td>Recommend keeping under 50 characters</td>
  </tr>
  <tr>
    <td>Link URL</td>
    <td>Required</td>
    <td>String</td>
    <td>The link for the emphasized link</td>
    <td></td>
  </tr>
</table>

## Component Relationships
### Button Variants in the Default UMD Design System
- CTA Button (Primary): Uses the Primary Button style from the UMD Design System for `<button>` elements
- Emphasized Link: Replaces the Secondary Button style for `<a>` elements to maintain semantic HTML

This separation ensures proper distinction between actions (buttons) and navigation (links).

### Related Components
- [[CTA Button]]: For actions that trigger processes or state changes
- [[Link]]: For inline links within content