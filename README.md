# Mundial Play

Progressive Web App for radio streaming based on the user's provided code.

This repository was created and populated by GitHub Copilot Chat Assistant from a user-provided single-file prototype. It contains a Vite + React starter with a PWA manifest and a simple service worker configured to avoid caching streaming audio.

## Scripts

- `npm install` — install dependencies
- `npm run dev` — start development server
- `npm run build` — build for production
- `npm run preview` — preview production build

## Notes

- The service worker intentionally avoids intercepting audio streams to prevent playback issues.
- Manifest icons use SVG data URLs for portability; you may replace them with real PNGs in `public/icons/` for best compatibility.

License: MIT
