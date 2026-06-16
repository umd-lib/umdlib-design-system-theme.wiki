## Design File

[Figma link](https://www.figma.com/design/SE3TBfjjirxES6H9g2EyvS/UMD-Libraries-Design-System?node-id=114-1046&t=A92PdAcQLBUZdrus-1)

## Introduction

The event component is used to display information about a single event, including its title, date, time, location, and an optional image. It is designed for use in event listings or as a standalone event summary.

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
      <td>Heading Level</td>
      <td>String</td>
      <td>Required</td>
      <td>The HTML heading level for the event title.</td>
      <td>Options: h2–h6. Defaults to h2. Choose based on the heading hierarchy of the page.</td>
    </tr>
    <tr>
      <td>Homepage Events</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Marks this event as part of the homepage events section, which adjusts its layout and styling for that context.</td>
      <td>Defaults to false. Leave unchecked for standard in-content event displays.</td>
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
      <td>Event Title</td>
      <td>String</td>
      <td>Required</td>
      <td>The title of the event.</td>
      <td>Recommended to limit to 100 characters for optimal display.</td>
    </tr>
    <tr>
      <td>Event URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>A link to the full event details page.</td>
      <td></td>
    </tr>
    <tr>
      <td>Event Description</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>A brief description of the event.</td>
      <td></td>
    </tr>
    <tr>
      <td>Event Date</td>
      <td>Date</td>
      <td>Optional</td>
      <td>The date of the event.</td>
      <td>Use the format "Day, Month Date" (e.g., "Friday, July 4").</td>
    </tr>
    <tr>
      <td>Event Time</td>
      <td>String</td>
      <td>Optional</td>
      <td>The time of the event.</td>
      <td>Use the format "HH:MM am/pm" (e.g., "2:00pm").</td>
    </tr>
    <tr>
      <td>Event Location</td>
      <td>String</td>
      <td>Optional</td>
      <td>The location or venue of the event.</td>
      <td></td>
    </tr>
    <tr>
      <td>Event Image</td>
      <td>Media Image URL</td>
      <td>Optional</td>
      <td>An image associated with the event.</td>
      <td></td>
    </tr>
    <tr>
      <td>Event Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the event image.</td>
      <td>Required if Event Image is used.</td>
    </tr>
  </tbody>
</table>
