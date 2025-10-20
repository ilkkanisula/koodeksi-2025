# Koodeksi 2025

SvelteKit homepage for Koodeksi.fi with AI-powered customer chatbot functionality.

## Commands

### Development
```bash
npm install           # Install dependencies
npm run dev           # Start development server (http://localhost:5173)
npm run check         # Run type checking (svelte-check)
npm run check:watch   # Run type checking in watch mode
```

### Building & Deployment
```bash
npm run build         # Build for production (Netlify)
npm run preview       # Preview production build locally
```

## Architecture

### SvelteKit 5 + Tailwind CSS v4
- Latest SvelteKit 5 with Svelte 5 runes (`$props`, `$state`, etc.)
- Tailwind CSS v4 with `@import` and `@theme` syntax
- TypeScript for type safety
- Netlify deployment with adapter

### Design System
Adapted from koodeksi2023 with modern 2025 approach:
- **Colors**: Sky-blue (#4AA4C5), Purple (#CC76E9), Blue (#0066CC)
- **Fonts**: Montserrat (body), Lato (accents)
- **Theme**: Dark theme with gradient glow effects
- **CSS**: Tailwind v4 with CSS variables in `src/app.css`

### Backend Integration
- Server-side routes call `my-backend` API
- No authentication required (public chatbot)
- Environment variable: `KOODEKSI_API_URL`
  - Production: `https://my-backend-still-thunder-9705.fly.dev`
  - Local dev: `http://127.0.0.1:8000`

### API Routes Pattern
```typescript
// src/routes/api/chat/+server.ts
import { KOODEKSI_API_URL } from '$env/static/private';

export async function POST({ request }) {
  const { question } = await request.json();

  const response = await fetch(`${KOODEKSI_API_URL}/api/endpoint`, {
    method: 'POST',
    headers: { 'Content-Type': 'application/json' },
    body: JSON.stringify({ question })
  });

  return response;
}
```

## Deployment

### Netlify Configuration
- Site ID: `0465703d-9cc4-4c42-b2d9-a7fd9766c873`
- Domain: `koodeksi.fi`
- Auto-deploy from `main` branch
- PR previews enabled

### Environment Variables (Netlify)
Set in Netlify dashboard:
```
KOODEKSI_API_URL=https://my-backend-still-thunder-9705.fly.dev
```

## Development Notes

### Type Checking
Always use `npm run check` (not `typecheck`) for Svelte type checking.

### Svelte 5 Runes
Use modern Svelte 5 syntax:
```svelte
<script lang="ts">
  let { children } = $props();
  let count = $state(0);
  let doubled = $derived(count * 2);
</script>
```

### Tailwind v4
Define custom properties in `src/app.css` using `@theme`:
```css
@theme {
  --color-brand-sky: #4AA4C5;
  --font-family-sans: 'Montserrat', ui-sans-serif, system-ui, sans-serif;
}
```

### Local Backend Development
```bash
# Terminal 1: Start backend
cd ../my-backend && uv run fastapi dev

# Terminal 2: Update env and start frontend
echo "KOODEKSI_API_URL=http://127.0.0.1:8000" > .env
npm run dev
```

## Project Structure
```
koodeksi-2025/
├── src/
│   ├── routes/
│   │   ├── +page.svelte          # Homepage
│   │   ├── +layout.svelte        # Root layout (imports app.css)
│   │   └── api/                  # Server-side API routes
│   ├── lib/                      # Shared components and utilities
│   └── app.css                   # Tailwind v4 + theme configuration
├── static/                       # Static assets
├── .env                          # Local environment variables (gitignored)
├── .env.example                  # Example environment variables
├── netlify.toml                  # Netlify deployment config
├── svelte.config.js              # SvelteKit config (Netlify adapter)
└── package.json
```

## Related Projects
- **Backend**: `../my-backend/` - FastAPI with OpenAI agents
- **Old site**: `/Users/ilkkanisula/work/koodeksi/koodeksi2023/` - Design reference

## Copyright
© Koodeksi 2025 - Y-tunnus 2693033-7
