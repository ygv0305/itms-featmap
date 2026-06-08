# ITMS Feature Map

An interactive HTML version of the ITMS feature map, adapted from the published MindMup Atlas export and enhanced for web hosting.

## Overview

This project preserves the original node-based map experience from MindMup while adding smoother navigation for desktop and mobile use.

## Features

- Node-level interaction based on the original Atlas map
- Mouse wheel and trackpad zoom
- Click-and-drag panning
- Touch-friendly pinch zoom and one-finger pan
- Double-tap zoom on mobile
- Standalone static site with no build step

## Project Structure

```text
.
|-- index.html
|-- README.md
`-- server.js
```

## Getting Started

This project is a static site, so no dependency installation is required.

To preview it locally, serve the folder over HTTP:

```powershell
node .\server.js
```

Then open:

```text
http://127.0.0.1:4173
```
