## Introduction

The Hero Search (Homepage Hero Search Box) is a **specialized component built specifically for the UMD Libraries homepage**. It is the primary **gateway to the Libraries' search features** — surfacing the **UMD Discover** and **Search All** tools as tabs, along with optional quick-action shortcuts, resource links, and a feedback prompt over a hero background image.

> **Specialized component.** This is not a general-purpose content component. It is purpose-built for the Libraries homepage as the entry point into search, and is not intended for use on standard content pages.

It is composed of two components: the **Hero Search** (the parent box) and one or more **Hero Search Quick Action** components placed inside it. The search tabs reuse the [[Tab]] component's behavior, so the `umd-libraries-tabs` library is loaded automatically as a dependency.

## Component Structure

### Hero Search (Parent)

#### Props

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
      <td>Component ID</td>
      <td>String</td>
      <td>Optional</td>
      <td>An ID for the component, useful for in-page anchor linking.</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### Slots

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
      <td>Page Title</td>
      <td>String</td>
      <td>Optional</td>
      <td>The main heading for the page. It is visually hidden and read by screen readers only.</td>
      <td>Defaults to "UMD Libraries".</td>
    </tr>
    <tr>
      <td>Search Title</td>
      <td>String</td>
      <td>Optional</td>
      <td>The heading displayed above the search tabs.</td>
      <td>Defaults to "Search".</td>
    </tr>
    <tr>
      <td>Learn More Link Text</td>
      <td>String</td>
      <td>Optional</td>
      <td>Text for the support link next to the search title.</td>
      <td>Defaults to "Learn about search options". Only shown when Learn More URL is set.</td>
    </tr>
    <tr>
      <td>Learn More URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>URL for the support link next to the search title.</td>
      <td></td>
    </tr>
    <tr>
      <td>UMD Discover URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>Base URL for UMD Discover. The search term is appended directly to this URL.</td>
      <td></td>
    </tr>
    <tr>
      <td>Search All URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>URL for the Search All form. The search term is appended as a "query" parameter.</td>
      <td></td>
    </tr>
    <tr>
      <td>UMD Discover Input Placeholder</td>
      <td>String</td>
      <td>Optional</td>
      <td>Placeholder text for the UMD Discover search input.</td>
      <td>Defaults to "Search for books, articles, journals, and more...".</td>
    </tr>
    <tr>
      <td>Search All Input Placeholder</td>
      <td>String</td>
      <td>Optional</td>
      <td>Placeholder text for the Search All search input.</td>
      <td>Defaults to "Search libraries collections, websites, research guides and more...".</td>
    </tr>
    <tr>
      <td>UMD Discover Tab Description</td>
      <td>String</td>
      <td>Optional</td>
      <td>Short description displayed below the UMD Discover search input.</td>
      <td></td>
    </tr>
    <tr>
      <td>Search All Tab Description</td>
      <td>String</td>
      <td>Optional</td>
      <td>Short description displayed below the Search All search input.</td>
      <td></td>
    </tr>
    <tr>
      <td>Quick Actions</td>
      <td>UMD Lib Hero Search Quick Action component(s)</td>
      <td>Optional</td>
      <td>Place Hero Search Quick Action components here to add shortcut links in the UMD Discover quick-actions dropdown.</td>
      <td></td>
    </tr>
    <tr>
      <td>Resources Section Title</td>
      <td>String</td>
      <td>Optional</td>
      <td>Heading for the resources section.</td>
      <td>Defaults to "Resources". Only shown when resource links are added.</td>
    </tr>
    <tr>
      <td>Resource Links</td>
      <td>UMD Lib Emphasized Link component(s)</td>
      <td>Optional</td>
      <td>Place Emphasized Link components here to list resource shortcuts below the search.</td>
      <td></td>
    </tr>
    <tr>
      <td>Feedback Link Text</td>
      <td>String</td>
      <td>Optional</td>
      <td>The linked portion of the feedback footer text.</td>
      <td>Defaults to "this feedback form". Only shown when Feedback Form URL is set.</td>
    </tr>
    <tr>
      <td>Feedback Form URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>URL for the feedback form link in the footer.</td>
      <td></td>
    </tr>
    <tr>
      <td>Hero Image URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>URL of the hero background image.</td>
      <td></td>
    </tr>
    <tr>
      <td>Hero Image Alt Text</td>
      <td>String</td>
      <td>Conditional</td>
      <td>Alt text for the hero image.</td>
      <td>Required if Hero Image URL is used.</td>
    </tr>
    <tr>
      <td>Hero Image Caption</td>
      <td>WYSIWYG</td>
      <td>Optional</td>
      <td>Caption text displayed over the hero image.</td>
      <td></td>
    </tr>
  </tbody>
</table>

### Hero Search Quick Action

One Quick Action component is placed inside the parent's **Quick Actions** slot for each shortcut. Each renders a link that points the entered search term at a specific content type and search tool.

#### Props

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
      <td>ID</td>
      <td>String</td>
      <td>Required</td>
      <td>A unique identifier for this quick action link (e.g., "search-dropdown-articles").</td>
      <td></td>
    </tr>
  </tbody>
</table>

#### Slots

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
      <td>Content Type</td>
      <td>String</td>
      <td>Optional</td>
      <td>The search target content type (e.g., "Articles").</td>
      <td></td>
    </tr>
    <tr>
      <td>Search Tool</td>
      <td>String</td>
      <td>Optional</td>
      <td>The search tool (e.g., "UMD Discover").</td>
      <td></td>
    </tr>
    <tr>
      <td>URL</td>
      <td>String</td>
      <td>Required</td>
      <td>The fallback URL used when no search term has been entered.</td>
      <td></td>
    </tr>
    <tr>
      <td>Search URL</td>
      <td>String</td>
      <td>Optional</td>
      <td>The base URL that the search term is appended to (Primo format — query=any,contains,{term}).</td>
      <td>If omitted, falls back to URL.</td>
    </tr>
  </tbody>
</table>

## Embedded Components

- **[[Emphasized Link]]** — used to populate the **Resource Links** slot.
- **[[Tab]]** — the search tab behavior is shared with the Tab component (loaded automatically as the `umd-libraries-tabs` dependency).
