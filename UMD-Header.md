## Introduction

The UMD Header component renders the university-wide header required on all UMD sites. It provides links to central UMD resources including search, events, news, schools, admissions, and giving. Each feature can be individually toggled on or off.

It should be placed in the Header region via Drupal Block Layout, positioned before the Navigation component.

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
      <td>Show Search</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Displays a search link in the header.</td>
      <td>Defaults to false. Provide a Search Destination URL if enabled.</td>
    </tr>
    <tr>
      <td>Search Destination</td>
      <td>String (URL)</td>
      <td>Conditional</td>
      <td>The URL the search feature points to.</td>
      <td>Required if Show Search is enabled.</td>
    </tr>
    <tr>
      <td>Show Events</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Displays an events link in the header.</td>
      <td>Defaults to false.</td>
    </tr>
    <tr>
      <td>Show News</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Displays a news link in the header.</td>
      <td>Defaults to false.</td>
    </tr>
    <tr>
      <td>Show Schools</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Displays a schools link in the header.</td>
      <td>Defaults to false.</td>
    </tr>
    <tr>
      <td>Show Admissions</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Displays an admissions link in the header.</td>
      <td>Defaults to false.</td>
    </tr>
    <tr>
      <td>Show Support (Giving)</td>
      <td>Boolean</td>
      <td>Optional</td>
      <td>Displays a giving/support link in the header.</td>
      <td>Defaults to false. Provide a Giving Destination URL if enabled.</td>
    </tr>
    <tr>
      <td>Giving Destination</td>
      <td>String (URL)</td>
      <td>Conditional</td>
      <td>The URL the giving/support link points to.</td>
      <td>Required if Show Support is enabled.</td>
    </tr>
  </tbody>
</table>

This component has no configurable slots.
