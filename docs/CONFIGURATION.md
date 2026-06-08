# Configuration

## Project Configuration

All project configuration is defined in `package.json` and `tsconfig.json`.

### package.json Scripts

| Script | Description |
|--------|-------------|
| `dev` | Start Vite development server with hot reload |
| `build` | Build the application for production |
| `preview` | Preview the production build locally |

### TypeScript Configuration

The project uses TypeScript 5.9 with strict mode enabled. Configuration in `tsconfig.json` includes:

- Target: ES2020+
- Module: ESNext
- JSX: react-jsx
- Strict: enabled

### Vite Configuration

Configuration in `vite.config.ts`:

- **Plugins**: React, Tailwind CSS, Single-file output
- **Alias**: `@/` resolves to `src/` directory

### Tailwind CSS

Tailwind CSS 4 is configured via the `@theme` directive in `src/index.css`. Custom properties define:

- Color palette (canvas, ink, hairline, terminal colors)
- Font stacks (display and body fonts)

### Environment Variables

No environment variables are required. The application runs entirely client-side with no external dependencies or API calls.