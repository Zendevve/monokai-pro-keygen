# Development

## Development Setup

After installing dependencies, start the development server with hot module replacement:

```bash
npm run dev
```

The application will be available at `http://localhost:5173`. Vite automatically reloads when you save changes to source files.

## Project Structure

```
src/
├── App.tsx      # Main component (all UI in single file)
├── main.tsx     # React entry point
├── index.css    # Tailwind theme and global styles
└── utils/
    └── cn.ts    # Tailwind class name utility
```

## Code Style

- TypeScript with explicit types for function parameters and component props
- Tailwind CSS for styling (no separate CSS files for components)
- React hooks for state management (`useState`, `useCallback`)

## Dependencies

### Runtime
- `react` / `react-dom` (v19) - UI library
- `md5` - Hash computation for license generation
- `lucide-react` - Icon components

### Development
- `vite` (v7) - Build tool and dev server
- `@vitejs/plugin-react` - React plugin
- `tailwindcss` (v4) - CSS framework
- `typescript` (v5.9) - Type checking

## Path Aliases

The `@/` alias is configured to point to the `src/` directory. Import components without relative paths:

```typescript
import { cn } from "@/utils/cn";
```

## Editing the License Algorithm

The core logic lives in `src/App.tsx` in the `generateLicense` function. The algorithm:

1. Concatenates a fixed UUID prefix with the email address
2. Computes MD5 hash
3. Formats first 25 characters as `XXXXX-XXXXX-XXXXX-XXXXX-XXXXX`

To modify, edit the `VS_CODE_PREFIX` constant or the formatting logic in the function.