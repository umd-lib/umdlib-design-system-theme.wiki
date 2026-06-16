## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=135-385&t=A92PdAcQLBUZdrus-1)

## Introduction

The person component is used to display information about an individual, such as a staff member or faculty. It supports three display variants suited for different contexts: a full biographical profile, a compact list entry, or a card.

## Component Structure

### Variants

There are three variants: Bio, List, and Card.

#### 1. Bio

The default variant. Displays the full profile of an individual, including a description, contact details, and links. Best suited for individual profile pages or dedicated staff sections.

#### 2. List

A compact variant intended for use in listings or directories. Displays essential contact information without a detailed bio.

#### 3. Card

A card-style display for use within a multi-column layout. Displays the person's image, name, title, and a profile link.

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
      <td>Options: bio, list, card. Defaults to bio.</td>
    </tr>
    <tr>
      <td>Heading Level</td>
      <td>String</td>
      <td>Required</td>
      <td>The HTML heading level for the person's name.</td>
      <td>Options: h2–h6. Defaults to h2. Choose based on the heading hierarchy of the page.</td>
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
      <td>Person Name</td>
      <td>String</td>
      <td>Required</td>
      <td>The full name of the person.</td>
      <td></td>
    </tr>
    <tr>
      <td>Person Title</td>
      <td>String</td>
      <td>Optional</td>
      <td>The person's job title or role.</td>
      <td></td>
    </tr>
    <tr>
      <td>Telephone Number</td>
      <td>String</td>
      <td>Optional</td>
      <td>The person's phone number.</td>
      <td>Include area code. Use dot separation format: 555.555.1212.</td>
    </tr>
    <tr>
      <td>Email</td>
      <td>String</td>
      <td>Optional</td>
      <td>The person's email address.</td>
      <td></td>
    </tr>
    <tr>
      <td>Department</td>
      <td>String</td>
      <td>Optional</td>
      <td>The department the person belongs to.</td>
      <td></td>
    </tr>
    <tr>
      <td>Branch</td>
      <td>String</td>
      <td>Optional</td>
      <td>The branch or unit the person belongs to.</td>
      <td></td>
    </tr>
    <tr>
      <td>Pronouns</td>
      <td>String</td>
      <td>Optional</td>
      <td>The person's pronouns.</td>
      <td></td>
    </tr>
    <tr>
      <td>Office</td>
      <td>String</td>
      <td>Optional</td>
      <td>The person's office location.</td>
      <td></td>
    </tr>
    <tr>
      <td>Person Image</td>
      <td>Media Image URL</td>
      <td>Optional</td>
      <td>A photo of the person.</td>
      <td></td>
    </tr>
    <tr>
      <td>Person Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the person's photo.</td>
      <td>Required if Person Image is used.</td>
    </tr>
    <tr>
      <td>Profile Link</td>
      <td>Link</td>
      <td>Optional</td>
      <td>A link to the person's full profile page.</td>
      <td></td>
    </tr>
    <tr>
      <td>External Link</td>
      <td>Link</td>
      <td>Optional</td>
      <td>A link to an external profile (e.g., faculty page, personal site).</td>
      <td></td>
    </tr>
    <tr>
      <td>External Link Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Display text for the external link.</td>
      <td>Required if External Link is used.</td>
    </tr>
    <tr>
      <td>Bio Description</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>A biographical description of the person. Primarily used in the Bio variant.</td>
      <td></td>
    </tr>
  </tbody>
</table>
