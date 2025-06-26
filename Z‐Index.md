## Z-Index Usage Guidelines

Z-index values control the stacking order of elements on a page. For components that do not require a specific stacking order, avoid specifying a z-index in the CSS. However, for components that do require a defined stacking order, follow these guidelines:

### 0 - 99

Use z-index values from 0 to 99 for layers within a single component. **This range is only for components that are not designed to overlap with other components.** Use z-index to manage the stacking order of elements inside the component itself.

For example, in the Hero component: the hero image has a z-index of 0, the background gradient has a z-index of 1, and the hero content has a z-index of 2.

### 100 - 199

Reserved.

### 200 - 299

Use this range for third-tier components that need to overlap other components. This range is typically reserved for functional elements that are not part of the main content flow but still need to appear above general content.

For example, a "scroll to top" button should appear above general content components on the page, but remain below second-tier components such as a chat widget. Therefore, it should use a z-index value within this range.

### 300 - 399

Use this range for second-tier components that need to overlap other components. Z-index values in this range control the stacking order its overlap with other components.

For example, a chat widget should appear above general content components on the page, so it falls within this range.

### 400 - 499

Use this range for first-tier components that must always appear on top of all other elements on the page.

For example, the header navigation should always be above all other components, including the chat widget, to ensure constant accessibility.

### 500 - 599

This range is typically used by the Drupal admin interface and is reserved for that purpose. It is not recommended to use this range or higher for any design system components.

## Complicated Use cases

In cases where a component requires both internal stacking (within itself) and stacking relative to other components, use z-index values from 0 to 99 for elements inside the component. For elements that need to overlap with other components, use z-index values from the appropriate higher range (e.g., 300–499), depending on the required stacking context. Assign specific values as needed based on the situation.
