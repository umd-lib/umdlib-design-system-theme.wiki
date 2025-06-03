## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=81-44&t=m3Pnqs5iEKG1hfgB-1)

## Introduction

This is the custom side navigation component for the Libraries. It is based on the [UMD Terp Sidebar Menu](https://github.com/UMD-Digital/umd_terp_base/tree/master/modules/ut_sidebar_menu), but uses the UMD Libraries Design System's custom styles and functionality.

## Component Structure

This is not a component in the UMD Libraries Theme, but rather a block in the Drupal site.

This sidebar-style menu should be placed in the sidebar area of the layout and will not be displayed on small screens (less than 768px wide).

When configuring the block in the layout builder, you can select which Drupal menu to display. The menu will show one level above and one level below the current page.

## Related Child Components / Blocks

### [Block] Menu

Create the intended menu structure and functionality using Drupal's built-in features. It is recommended to use the same main menu as the primary navigation.