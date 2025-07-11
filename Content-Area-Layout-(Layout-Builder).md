All components other than those mentioned in the Base Layout section should be managed by Layout Builder. This includes the hero, title, breadcrumb, sidebar, etc.

When using Layout Builder, it is recommended to use only the "UMD Libraries Layout" option when adding a new section, as it should provide most of the needed layout options.

#### Page Structure

Pages can be divided into two main types:

##### 1. Pages with a Hero section

Ideally, use only two sections to set up the layout for these pages:

- **Hero section**  
   Use one section with the full-width layout from the UMD Libraries Layout.

- **Content section** (with or without sidebar)  
   Use one section from the UMD Libraries Layout. If the option exists, choose to use <main>. Based on the page content, you can set up the layout as needed. One thing to note is that the main content area should not use the full-width layout, since that is designed for elements (such as the hero) that take up the full width.

##### 2. Pages without a Hero section

Ideally, use only one section to set up the layout for these pages:

- **Content section** (with or without sidebar)  
   Use one section from the UMD Libraries Layout. If the option exists, choose to use <main>. Based on the page content, you can set up the layout as needed. One thing to note is that the main content area should not use the full-width layout, since that is designed for elements (such as the hero) that take up the full width.

_Note: It is recommended to have only one `<main>` element in the content area, which should wrap the main content of the page._