## Introduction

All components other than those mentioned in the Base Layout section should be managed by Layout Builder. This includes the hero, title, breadcrumb, sidebar, etc.

When using Layout Builder, it is recommended to use only the "UMD Libraries Layout" option when adding a new section, as it should provide most of the needed layout options.

_Note: It is recommended to have only one `<main>` element in the content area, which should wrap the main content of the page._

## Content Area Structure

The content area includes two main sections, the Hero Section and the Content Section.

### Hero Section

In the UMD Libraries Layout, when setting up the hero section, choose the full-width option to make sure there is no padding on the section.

### Content Section

In the UMD Libraries Layout, you can choose to enable the sidebar region or not.

#### Sidebar Structure (if applicable)

If a sidebar is needed, the component order should be set up as follows:

- Sidebar Navigation
- Search Filter (if applicable)

#### Main Content Structure

The component order within the main content section should be set up as follows:

- Breadcrumb (if applicable)
- UMD Lib Heading (if no hero section is used.)
- Main content (e.g., text, images, videos, etc.), use appropriate UMD Lib components to structure the content.

## Content Area Setup

### 1. Pages with a Hero section

Ideally, use only two sections to set up the layout for these pages:

- **Hero section**  
   Use one section with the full-width layout from the UMD Libraries Layout.

- **Content section** (with or without sidebar)  
   Use one section from the UMD Libraries Layout. If the option exists, choose to use `<main>`. Based on the page content, you can set up the layout as needed. One thing to note is that the main content area should not use the full-width layout, since that is designed for elements (such as the hero) that take up the full width.

<img alt="image" src="https://github.com/user-attachments/assets/38881af0-8439-4b96-b63e-65cb45d9e3be" />


### 2. Pages without a Hero section

Ideally, use only one section to set up the layout for these pages:

- **Content section** (with or without sidebar)  
   Use one section from the UMD Libraries Layout. If the option exists, choose to use `<main>`. Based on the page content, you can set up the layout as needed. One thing to note is that the main content area should not use the full-width layout, since that is designed for elements (such as the hero) that take up the full width.

<img alt="image" src="https://github.com/user-attachments/assets/90d95fd4-8a2a-4f09-826b-c3e18f801cf7" />

