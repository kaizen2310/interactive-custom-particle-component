# Interactive Custom Particle Component

![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)
![Technology: HTML Canvas](https://img.shields.io/badge/Technology-HTML%20Canvas-orange.svg)
![Dependencies: None](https://img.shields.io/badge/Dependencies-None-brightgreen.svg)

An interactive, full-screen text particle simulation built with vanilla HTML, CSS, and JavaScript. It combines a configurable text mask with a damped 2D wave equation to create ripples, wakes, pulses, rain effects, and glowing particle responses.

The project is dependency-free and contained in a single HTML file. It can be opened directly in a browser or deployed as a static website.

## Preview

![Interactive 2D wave particle text demo with the control panel open](assets/interactive-particle-preview.png)

## Table of Contents

- [Live Preview](#live-preview)
- [Highlights](#highlights)
- [How It Works](#how-it-works)
- [Getting Started](#getting-started)
- [Running Locally](#running-locally)
- [Using the Interface](#using-the-interface)
- [Control Reference](#control-reference)
- [Simulation Defaults](#simulation-defaults)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [Browser and Device Support](#browser-and-device-support)
- [Performance Tips](#performance-tips)
- [Troubleshooting](#troubleshooting)
- [Contributing](#contributing)
- [License](#license)

## Live Preview

Open `2d_wave_equation_text_matrix_v4_rain.html` directly in a modern browser, or serve the repository locally:

```bash
cd interactive-custom-particle-component
python3 -m http.server 8000
```

Visit:

```text
http://localhost:8000/2d_wave_equation_text_matrix_v4_rain.html
```

No package installation, build step, API key, or backend service is required.

## Highlights

- Full-screen, high-DPI-aware canvas rendering
- Damped 2D wave simulation with responsive ripple propagation
- Custom text mask rendered as a dot matrix
- Mouse and touch/pointer interaction
- Checker 2x2 and Bayer 4x4 ordered dithering
- Configurable grid pitch and dot diameter
- Topographic, radial halo, diagonal flow, and uniform backgrounds
- Optional rain drops and ambient twinkles
- Adjustable damping, impulse strength, brush radius, luminance, and glow
- Pulse ring, wake sweep, pause, single-step, clear, and reset actions
- Live HUD values for tick rate, grid size, energy, and simulation state

## How It Works

The simulation maintains three floating-point buffers:

```text
previous state -> current state -> next state
```

Each step uses neighboring wave values to calculate the next state and applies damping. Pointer movement and rain drops inject impulses into the field. The renderer combines:

1. A text mask generated from the configured text.
2. A background particle lattice generated for the viewport.
3. An ordered dither pattern controlling dot luminance.
4. The wave field modulating particle appearance.
5. Optional twinkles and glow effects.

Arrays are used instead of one DOM element per particle, keeping the component efficient for large grids.

## Getting Started

### Requirements

- A modern desktop or mobile browser
- Python 3 or another static server for local hosting
- A text editor only if you plan to customize the source

### Quick Start

```bash
git clone https://github.com/kaizen2310/interactive-custom-particle-component.git
cd interactive-custom-particle-component
python3 -m http.server 8000
```

Open `http://localhost:8000/2d_wave_equation_text_matrix_v4_rain.html`.

The HTML file can also be uploaded directly to GitHub Pages or another static hosting provider.

## Running Locally

### Open Directly

Open `2d_wave_equation_text_matrix_v4_rain.html` directly in a browser. This is the quickest preview option.

### Python

```bash
python3 -m http.server 8000
```

### Node.js

Serve static files without adding project dependencies:

```bash
npx serve .
```

### PHP

```bash
php -S localhost:8000
```

## Using the Interface

The interface contains a full-screen canvas and a collapsible control panel.

### Canvas

- Move the pointer over the canvas to create wakes when hover pulse mode is enabled.
- Press or click the canvas to inject a stronger circular impulse.
- Drag or tap on touch devices to interact with the wave field.
- The canvas rebuilds the particle grid whenever the browser viewport is resized.

### Control Panel

Use **Controls** in the upper-right corner to show or hide the settings panel.

The status pills in the upper-left corner display:

| HUD Field | Description |
| --- | --- |
| `TICK` | Current simulation tick rate |
| `CELL` | Grid pitch and dot size |
| `ENERGY` | Relative current wave energy |
| `STATE` | `RUN` or `PAUSED` |

## Control Reference

### Text and Grid

| Control | Description |
| --- | --- |
| `Custom Text` | Changes the text mask in real time; maximum length is 20 characters |
| `Grid Pitch` | Sets the spacing of the particle lattice |
| `Dot Size` | Sets the diameter of each rendered dot |
| `Tick Rate` | Changes the simulation update frequency from 5 to 60 Hz |

### Wave Settings

| Control | Description |
| --- | --- |
| `Wave Damping` | Controls how quickly a ripple loses energy |
| `Impulse Strength` | Sets the strength of pointer and effect impulses |
| `Impulse Radius` | Sets the radius of pointer impulses |
| `Dither Threshold` | Adjusts the threshold used by ordered dithering |
| `Ambient Twinkle` | Sets the number of randomly illuminated particles |

### Rendering

| Control | Description |
| --- | --- |
| `Dither` | Switches between Checker 2x2 and Bayer 4x4 |
| `Hover Pulse` | Enables or disables a pulse while hovering |
| `Letter Luminance` | Enables or disables luminance treatment for text particles |
| `Letter Brightness` | Sets the brightness of particles inside the text mask |
| `Glow Radius` | Sets the radius of the text glow |

### Background Patterns

| Pattern | Appearance |
| --- | --- |
| `Topographic` | Contour-like lattice variation |
| `Radial Halo` | Concentric variation around the viewport center |
| `Diagonal Flow` | Directional diagonal lattice variation |
| `Uniform` | Minimal pattern variation |

### Rain

| Control | Description |
| --- | --- |
| `Rain` | Enables or disables random drop impulses |
| `Drop Rate` | Sets the number of rain impulses per second |
| `Drop Strength` | Sets the intensity of each rain impulse |

### Actions

| Action | Description |
| --- | --- |
| `Pulse Ring` | Creates a centered ring impulse |
| `Wake Sweep` | Starts a traveling wake across the field |
| `Pause` | Freezes the wave simulation |
| `Resume` | Continues a paused simulation |
| `Step +1` | Advances exactly one wave step while paused |
| `Clear Wave` | Clears all wave values |
| `Reset` | Restores every setting to its default |

## Simulation Defaults

The initial configuration is defined in the inline script:

| Setting | Default |
| --- | --- |
| Text | `shreeparth` |
| Grid pitch | `4 px` |
| Dot size | `2 px` |
| Tick rate | `60 Hz` |
| Wave damping | `0.90` |
| Impulse strength | `1.0` |
| Impulse radius | `1` |
| Dither threshold | `0.05` |
| Ambient twinkles | `20` |
| Dither mode | Bayer 4x4 |
| Hover pulse | Off |
| Letter luminance | On |
| Letter brightness | `148` |
| Glow radius | `84 px` |
| Background | Topographic |
| Rain | On |
| Drop rate | `0.9 / second` |
| Drop strength | `0.55` |

## Project Structure

```text
.
├── 2d_wave_equation_text_matrix_v4_rain.html  # Complete demo
├── LICENSE                                    # MIT license
├── README.md                                  # Project documentation
└── .gitignore                                 # Common local files
```

The demo is fully contained in one HTML file:

- CSS styles are in the `<style>` block.
- HTML controls are in the `<body>`.
- Canvas setup, wave simulation, rendering, and event handlers are in the inline `<script>` block.

## Customization

### Change the Default Text

Edit the `defaults` object near the top of the inline script:

```javascript
text: 'shreeparth',
```

Replace `shreeparth` with the desired default text.

### Change Colors

The main interface colors are at the top of the `<style>` block:

```css
:root {
  --bg: #0a0a0a;
  --panel: rgba(16, 16, 16, 0.92);
  --border: rgba(255, 255, 255, 0.14);
  --text: #e5e5e5;
  --muted: #8c8c8c;
  --accent: #ededed;
}
```

Particle colors are defined inside the script:

```javascript
const BG_COLOR = '#0a0a0a';
const BASE_DOT_COLOR = '#7b7b7b';
const WHITE_DOT_COLOR = '#ededed';
```

### Change Default Simulation Values

Edit the `defaults` object to change the initial text, grid pitch, tick rate, damping, brightness, rain behavior, background pattern, or other settings.

### Integrate the Component

This repository is a standalone demo rather than a framework package. To reuse it in another application:

1. Copy the canvas, controls, and inline script.
2. Scope or rename the DOM element IDs.
3. Adapt control event handlers to the target framework.
4. Serve the result statically or bundle it with your application.

## Browser and Device Support

Recommended browsers:

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Apple Safari

Required browser APIs:

- HTML Canvas 2D context
- `requestAnimationFrame`
- Pointer events
- `Float32Array`
- CSS viewport units

The layout is responsive across desktop and mobile viewports. Smaller devices can benefit from a larger grid pitch or lower tick rate.

## Performance Tips

Performance depends mainly on viewport size, grid pitch, tick rate, and device capabilities.

- Increase `Grid Pitch` to reduce the number of particles.
- Lower `Tick Rate` on slower devices.
- Reduce `Dot Size` if rendering becomes too expensive.
- Disable rain when it is not needed.
- Lower the ambient twinkle count.
- Close other resource-intensive browser tabs.

## Troubleshooting

### The page is blank

- Confirm JavaScript is enabled.
- Open the browser developer console and look for script errors.
- Try a local static server instead of opening the file directly.

### Controls do not appear

- Click **Controls** in the upper-right corner.
- Confirm that JavaScript loaded successfully.
- Refresh the page after editing the HTML.

### The animation is slow

- Increase grid pitch.
- Lower tick rate.
- Disable rain.
- Reduce ambient twinkles.
- Close other resource-intensive browser tabs.

### Touch interaction does not work

- Use a browser with pointer-event support.
- Test a current mobile browser.
- Try rotating the device or refreshing the page.

## Contributing

Contributions are welcome. Useful areas include additional backgrounds, responsive controls, accessibility improvements, alternative particle renderers, preset configurations, documentation, and examples.

Before contributing:

1. Fork the repository.
2. Create a focused feature branch.
3. Make the smallest change that addresses the improvement.
4. Test in at least one desktop and one mobile browser.
5. Open a pull request describing the behavior and include screenshots or a recording when relevant.

## License

This project is licensed under the [MIT License](LICENSE).

Copyright (c) 2026 Shreeparth Torawane
