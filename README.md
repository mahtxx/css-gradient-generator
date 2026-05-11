# CSS Gradient Generator

Build beautiful CSS gradients visually with a live full-screen preview and one-click copy.

🔗 **[Live Demo](https://mahtxx.github.io/css-gradient-generator/)**

## Features

- 🎨 3 gradient types: Linear, Radial, Conic
- 🔄 Angle slider for linear and conic gradients
- ➕ Add/remove unlimited color stops
- 🎯 Per-stop color picker and position slider
- 👁 Full-screen live preview updates instantly
- 📋 Copy CSS output with one click

## How to Customize

### Change the default colors
Find the `stops` array in the script:
```js
let stops = [
  { color: '#7c3aed', pos: 0 },
  { color: '#3b82f6', pos: 50 },
  { color: '#06b6d4', pos: 100 }
];
```

### Change default gradient type
```js
let gradType = 'radial'; // 'linear', 'radial', or 'conic'
let angle = 180;         // degrees
```

### Add a randomize button
```js
document.getElementById('randomBtn').addEventListener('click', () => {
  stops = stops.map(s => ({
    color: '#' + Math.floor(Math.random()*16777215).toString(16).padStart(6,'0'),
    pos: s.pos
  }));
  renderStops(); render();
});
```

## Tech Stack
- Vanilla HTML/CSS/JS
- No dependencies — uses native CSS gradients
