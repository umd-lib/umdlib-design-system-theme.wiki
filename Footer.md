## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=86-513&t=A92PdAcQLBUZdrus-1)

## Introduction

The footer component displays the site-wide footer, including the institution's contact information, navigation menus, legal links, and social media links. It should be placed in the Footer region via Drupal Block Layout.

For placement guidance, see [[Base Layout (Drupal Block Layout)]].

## Component Structure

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
      <td>Telephone Number</td>
      <td>String</td>
      <td>Optional</td>
      <td>The main telephone number for the institution.</td>
      <td>Include area code. Use dot separation format: 555.555.1212.</td>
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
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Institution Name</td>
      <td>String</td>
      <td>Optional</td>
      <td>The name of the institution or department displayed in the footer.</td>
    </tr>
    <tr>
      <td>Full Address</td>
      <td>String</td>
      <td>Optional</td>
      <td>The full mailing address of the institution or department.</td>
    </tr>
    <tr>
      <td>Footer Menu</td>
      <td>Footer menu block</td>
      <td>Optional</td>
      <td>The footer navigation menu. Each top-level menu item should be placed as a separate component.</td>
    </tr>
    <tr>
      <td>Legal Menu</td>
      <td>Legal menu block</td>
      <td>Optional</td>
      <td>Legal links such as a privacy policy or accessibility statement.</td>
    </tr>
    <tr>
      <td>Social Media</td>
      <td>UMD DS Social Icons block</td>
      <td>Optional</td>
      <td>Social media icon links. Requires the UMD Libraries Social Icons package to be installed.</td>
    </tr>
  </tbody>
</table>

## Related Packages

- [UMD Libraries Social Icons](https://github.com/umd-lib/umdds-social-icons) — required for the Social Media slot.
