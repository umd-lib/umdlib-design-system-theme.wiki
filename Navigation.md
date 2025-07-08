## Design file

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=1-100&t=k1N2DHInlddWno0m-1)

## Introduction

This is the custom navigation component for the Libraries. It removes the additional sidebar button on the left side of the logo to avoid user confusion caused by redundant navigation. The sidebar-style menu appears only on small screens (width < 1240px). This header navigation supports only two levels of menus to simplify the user experience and prevent complicated navigation. While the main navigation links serve as regular links, the utility navigation links can also be used as shortcuts to utility features.

## Component Structure

The navigation component consists of three slots: "Main Navigation", "Utility Navigation", and "Search". The main navigation slot is for primary navigation links, the utility navigation slot is for sub-navigation links and additional information, and the search slot is for search functionality.

Visually, the main and utility navigation are displayed as a two-row horizontal navigation bar. The main navigation links appear on the bottom row, while the utility navigation links are on the top row. The search and utility navigation share the same row, with the search positioned to the right of the utility navigation.

### Slots

<table>
  <tr>
    <td>Field</td>
    <td>Type</td>
    <td>Requirement</td>
    <td>Description</td>
  </tr>
  <tr>
    <td>Main Navigation</td>
    <td>Block</td>
    <td>Required</td>
    <td>
      This serves as the primary navigation for the website. It should include only internal links; functional elements should not be placed here.
    </td>
  </tr>
  <tr>
    <td>Utility Navigation</td>
    <td>Block</td>
    <td>Optional</td>
    <td>
     This serves as sub-navigation to the main navigation. In addition to sub-content, additional information such as system status or search can be placed here. There are two types of dropdowns available: a regular two-level link dropdown and a utility block content dropdown for further customization.
    </td>
  </tr>
  <tr>
    <td>Search</td>
    <td>WYSIWYG</td>
    <td>Optional</td>
    <td>
      If a search option is needed in the navigation, insert the raw HTML code for the search feature into this slot using the WYSIWYG editor.
    </td>
  </tr>
</table>

## Related Child Components / Blocks

### [Block] Menu

Create the intended menu structure and functionality using Drupal's built-in functions. There can be two different menus: one for the main navigation and an optional one for the utility navigation.

Menus can be placed under the Main Navigation or Utility Navigation slots in the navigation component.

The initial visibility level should be 1, and the number of levels to display can be set to 2 (to allow dropdowns for each top-level menu item).

### [Component] UMD Lib Utility

This is the custom utility component for the Libraries. It displays utility features such as location hours and system status. It can only be placed under the Utility Navigation slot in the navigation component.

## Specifications

### Breakpoints

**1240px**: This is the breakpoint at which the sidebar-style menu appears on small screens. This custom breakpoint is designed for the main Libraries website to address responsive design needs.

### Logo

The logo height is limited to 64px, with no restriction on width. The logo should maintain its original aspect ratio.

To replace the logo, simply replace the `logo.svg` and `logo-dark.svg` files in the theme's assets folder. The logo should be a vector image (SVG) for optimal scalability and performance.
