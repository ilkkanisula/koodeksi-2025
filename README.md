# Koodeksi 2025

SvelteKit 5 homepage for [Koodeksi.fi](https://koodeksi.fi) with AI-powered customer chatbot functionality.

## Features

- 🚀 Latest SvelteKit 5 with Svelte 5 runes
- 🎨 Tailwind CSS v4 with custom brand colors
- 🔗 Backend API integration (my-backend)
- 🤖 AI chatbot support (coming soon)
- 🌐 Netlify deployment with auto-deploy from main
- 📱 Responsive design with gradient effects

## Quick Start

```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Type checking
npm run check

# Build for production
npm run build

# Preview production build
npm run preview
```

## Development

### Local Backend Development

```bash
# Use local backend instead of production
echo "KOODEKSI_API_URL=http://127.0.0.1:8000" > .env
npm run dev
```

### Environment Variables

Copy `.env.example` to `.env` and configure:

```env
KOODEKSI_API_URL=https://my-backend-still-thunder-9705.fly.dev  # or http://127.0.0.1:8000
```

## Deployment

Deploys automatically to Netlify from `main` branch:
- Domain: `koodeksi.fi`
- Site ID: `0465703d-9cc4-4c42-b2d9-a7fd9766c873`

Set environment variables in Netlify dashboard.

## Project Structure

```
koodeksi-2025/
├── src/
│   ├── routes/              # SvelteKit routes
│   │   ├── +page.svelte    # Homepage
│   │   └── +layout.svelte  # Root layout
│   ├── lib/                 # Shared components
│   └── app.css             # Tailwind + theme
├── static/                  # Static assets
└── netlify.toml            # Netlify config
```

## Tech Stack

- **Framework**: SvelteKit 5.43.2
- **UI**: Svelte 5.39.5
- **Styling**: Tailwind CSS 4.1.14
- **Fonts**: Montserrat, Lato
- **Deployment**: Netlify
- **Backend**: FastAPI (my-backend)

## Related Projects

- Backend API: [my-backend](../my-backend/)
- Original design: [koodeksi2023](https://github.com/ilkkanisula/koodeksi2023)

## Documentation

See [CLAUDE.md](./CLAUDE.md) for detailed development documentation.

## License

© Koodeksi 2025 - Y-tunnus 2693033-7
