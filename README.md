# Exhibition Timeline Prototype

An interactive exhibition timeline built with [vis-timeline](https://visjs.github.io/vis-timeline/docs/timeline/) for visually displaying historical events in a museum or exhibition context.

## Overview

This prototype demonstrates how to use the **vis-timeline** library to create an interactive, scrollable timeline of historical events. It is designed as a starting point for museum exhibition displays, digital history projects, and interactive storytelling interfaces.

## Features

- 🕰️ Interactive horizontal timeline with zoom and pan
- 📅 Events organized by category (groups) such as Art, Science, Politics, and Culture
- 🎨 Color-coded event types for quick visual scanning
- 🖱️ Click-to-select events with detail tooltips
- 📱 Responsive layout for desktop and large-screen displays
- 🔍 Range items show event duration; point items show single moments

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/zhub9006/exhibition-timeline-prototype.git
   cd exhibition-timeline-prototype
   ```

2. Open `index.html` in a modern browser — no build step required!

> The prototype loads vis-timeline from a CDN, so an internet connection is needed on first load.

## How It Works

The `index.html` file sets up a minimal vis-timeline instance:

1. **Container** – A `<div id="visualization">` element hosts the timeline.
2. **Items** – A `vis.DataSet` of historical events, each with a `start`, optional `end`, `content`, `group`, and `type` (`box`, `point`, `range`, `background`).
3. **Groups** – A `vis.DataSet` defining categories (Art, Science, Politics, Culture) that items are assigned to.
4. **Options** – Configuration for orientation, stacking, zoom range, locale, and tooltips.
5. **Timeline** – `new vis.Timeline(container, items, groups, options)` renders everything.

## vis-timeline Key Concepts

| Concept    | Description                                                                 |
|------------|-----------------------------------------------------------------------------|
| **Item**   | A single event on the timeline. Types: `box`, `point`, `range`, `background`|
| **Group**  | A lane/row that clusters related items together                             |
| **DataSet**| A reactive data structure that auto-updates the timeline when changed        |
| **Options**| Controls for orientation, editing, zoom, locale, styling, and more          |

## Customization Ideas

- Add real exhibition data from a JSON file or API
- Use `template` option for custom HTML rendering of items (images, links)
- Enable `editable: true` for drag-and-drop event reordering
- Add `tooltipOnItemUpdateTime` for time-range tooltips
- Style groups with `className` and custom CSS
- Integrate with a CMS or headless API for content management

## Reference Repositories

- [visjs/vis-timeline](https://github.com/visjs/vis-timeline) – Official library & examples
- [kenkaohy/visTimeline_demo](https://github.com/kenkaohy/visTimeline_demo) – vis-timeline demo
- [diegoquesada/chronos-timeline](https://github.com/diegoquesada/chronos-timeline) – Historical events visualizer
- [Piraeus-Technology/world-history-timeline](https://github.com/Piraeus-Technology/world-history-timeline) – World history timeline app
- [nahomaraya/wikidata-timetrail](https://github.com/nahomaraya/wikidata-timetrail) – Wikidata-powered timeline builder

## License

MIT
