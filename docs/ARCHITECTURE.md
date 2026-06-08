# Architecture

## Overview

This project is a single-page React application built with Vite for fast development and optimized builds. It generates Monokai Pro license keys client-side without any backend services.

## Tech Stack

- **React 19** - UI library with hooks for state management
- **Vite 7** - Build tool and development server
- **Tailwind CSS 4** - Utility-first CSS framework
- **TypeScript** - Type safety and developer experience
- **MD5** - Hash algorithm for license generation

## Project Structure

```
monokai-pro-license-key-generation/
├── src/
│   ├── App.tsx        # Main application component
│   ├── main.tsx       # React entry point
│   ├── index.css      # Global styles and theme tokens
│   └── utils/
│       └── cn.ts      # Tailwind class utility
├── docs/              # Project documentation
├── vite.config.ts     # Vite configuration
└── package.json       # Dependencies and scripts
```

## Architecture Details

### Core Module: `src/App.tsx`

The application is organized as a single `App.tsx` file with the following components:

- **Nav** - Sticky navigation header with branding
- **Hero** - Email input form and primary call-to-action
- **TerminalCard** - Displays generated license key with copy buttons
- **HowItWorks** - Three-step explanation of the license generation process
- **Instructions** - Step-by-step guide for VS Code activation
- **Footer** - Page footer with navigation links

### License Generation Algorithm

The license key is generated as follows:

```typescript
const hash = md5(VS_CODE_PREFIX + email.trim().toLowerCase());
const key = hash.slice(0, 25).replace(/(.{5})/g, "$1-").slice(0, -1);
```

Where `VS_CODE_PREFIX` is a constant UUID: `fd330f6f-3f41-421d-9fe5-de742c5c4c0`

### Styling

All styles are defined in `src/index.css` using Tailwind CSS 4's `@theme` directive. The custom theme includes:

- Monokai-inspired color palette (black, grays, terminal colors)
- SF Pro Rounded for display typography
- System fonts for body text

### Build Configuration

Vite is configured with:

- React plugin for JSX transform
- Tailwind CSS plugin
- Single-file output mode (bundles CSS into HTML)
- Path alias `@/` pointing to `src/` directory