# Lumix Studio Media Suite

A browser-based photo editor and batch processing studio. Everything except the optional AI anime pass runs locally in the browser on a canvas, so your images stay on your machine.

## What it does

- **Resolution and scaling**: 4K, 2K, 1080p and 720p presets, social sizes (square, 4:5 portrait, 9:16 story/reel, banner, YouTube thumbnail), aspect lock, and four resampling modes (bicubic, sharp, bilinear, nearest neighbor).
- **Crop and geometry**: free crop or fixed ratios (1:1, 16:9, 9:16, 4:3, 3:2, 4:5, 21:9), rotate and flip.
- **Color grading**: exposure, contrast, saturation and more, plus presets like Teal & Orange, Golden Hour, Nordic Chill, Film Noir B&W, Vintage 70s, Vivid Nature and Cyberpunk Neon, with a live histogram and before/after compare slider.
- **Anime art transformation**: an instant algorithmic anime/cel-shade engine in the canvas, and an optional AI style transfer (modern anime, Ghibli, Shinkai, comic toon, classic 2D, cyberpunk, kawaii) through Gemini.
- **Format and export**: JPEG, PNG and WebP with quality control, metadata and keywords.
- **Batch queue**: apply one recipe to many files, bulk rename with patterns (`Asset_{nn}`, `Shoot_{date}_{nn}`, `{name}_{res}`), and download everything as a ZIP.

## Run it locally

Needs Node 22.18 or newer (Node 24 recommended).

```bash
npm install
cp .env.example .env   # add GEMINI_API_KEY to enable the AI anime pass
npm run dev            # http://localhost:3000
```

The AI anime button needs `GEMINI_API_KEY`. Without it, the rest of the editor, including the algorithmic anime engine, works normally.

## Production

```bash
npm run build
npm start              # serves dist/ and the /api routes on $PORT (default 3000)
```

## Scripts

| Script | What it does |
| --- | --- |
| `npm run dev` | Express + Vite dev server with hot reload |
| `npm run build` | Production build into `dist/` |
| `npm start` | Production server |
| `npm run lint` | TypeScript type check |

## API

- `GET /api/health` returns `{ status, hasApiKey }`.
- `POST /api/ai-anime-stylize` takes `{ imageBase64, mimeType, stylePreset, customPrompt }` and returns the stylized image as a data URL.
