# Focal Grid

Focal Grid is a GIS-based interactive web map for exploring the spatial structure of the Dutch public electricity network. It renders the grid as fast map layers (vector tiles) and adds clickable substation markers with contextual metadata, so you can quickly understand where different voltage segments and assets are located.

## Features

- Toggle connection line layers: `Laagspanning` (Low voltage), `Middenspanning` (Medium voltage), `Hoogspanning` (High voltage)
- Toggle substation categories (e.g. `LS Stations`, `MS-LS Stations`, `MS Stations`, `HS Stations`)
- Click-through station popups showing details like capacity, voltage class, priority, last inspection date, and planning status
- Planning/what-if tools: draw and delete polygons
- Asset placement: place and delete asset markers (Solar and EV Stations)
- View modes: switch between the grid-styled basemap and satellite imagery, and toggle a 3D tilt view

## Data & approach

Focal Grid is built around common GIS building blocks: vector tile layers for linework and GeoJSON-backed point/marker data for stations and user-placed assets. This combination keeps the visualization responsive while still enabling interactive edits on top of the underlying network map.

![Demo GIF of Focal Grid App](src/fg.gif)