# Getting Started

## Prerequisites

- Node.js 18+ (recommended: latest LTS)
- npm or yarn package manager

## Installation

Clone the repository and install dependencies:

```bash
git clone <repository-url>
cd monokai-pro-license-key-generation
npm install
```

## Development

Start the development server:

```bash
npm run dev
```

This launches Vite's development server at `http://localhost:5173`. The service worker and HMR are enabled for fast reloads.

## Building for Production

Build the application:

```bash
npm run build
```

Output is generated in the `dist/` directory. The build uses `vite-plugin-singlefile` to bundle all assets into a single HTML file for easy deployment.

## Previewing the Build

To preview the production build locally:

```bash
npm run preview
```

## Browser Support

The application works in all modern browsers that support ES2020 JavaScript and CSS custom properties.