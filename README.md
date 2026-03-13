# Bumper Banner Crop

A browser-based tool for cropping and positioning banner images across multiple viewport sizes with synchronized editing.

## Features

- **Three synchronized views**: Ultra-wide source (3200×900), Desktop crop (1920×344), and Mobile crop (390×212)
- **Pixel-locked movement**: Moving a layer 1px in one view moves it 1px in all views
- **Layer management**: Add, reorder, rename, and toggle visibility of multiple image layers
- **Dock groups**: Link layers together to move as a unit
- **Icon zone previews**: Visual guides for icon positioning in each viewport
- **Export options**:
  - Composite PNG export
  - ZIP export with all layers as separate PNGs + manifest.json
  - ZIP import to restore previous sessions

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Python 3.x (for local development server) or any static file server

### Running Locally

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/bumper-banner-crop.git
   cd bumper-banner-crop
   ```

2. Start a local server:
   ```bash
   python -m http.server 8000
   ```

3. Open your browser to `http://localhost:8000`

## Usage

### Loading Images

1. **Background**: Click the "Background" layer row in the sidebar or drag an image onto the ultra-wide panel
2. **Additional layers**: Click "ADD LAYER" button or drag images onto any canvas

### Positioning Layers

- **Drag layers** directly on any canvas to reposition
- Movement is synchronized across all three views
- Use the layer list to select, rename, or toggle visibility

### Crop Adjustments

- **Desktop and Mobile crops** can be repositioned by dragging within their panels
- Use the overlay toggles in the sidebar to show/hide:
  - Icon zones (positioning guides)
  - Nav overlay (44px header region)
  - Gradient overlays

### Exporting

- **Export Composite**: Saves the composited banner as PNG
- **Export ZIP**: Saves all layers individually with a manifest.json
- **Import ZIP**: Restores a previously exported session

## Viewport Specifications

| View | Dimensions | Icon Position | Icon Size |
|------|------------|---------------|-----------|
| Ultra-wide | 3200×900 | 16px left, centered vertically | 124×124 |
| Desktop | 1920×344 | 320px left, 46px bottom | 96×96 |
| Mobile | 390×212 | 12px left, 13px top | 80×80 |

## File Structure

```
bumper-banner-crop/
├── index.html      # Main application HTML and JavaScript
├── styles.css      # Application styles
├── LICENSE         # MIT License
└── README.md       # This file
```

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

Built for RetroAchievements.org banner management workflow.
