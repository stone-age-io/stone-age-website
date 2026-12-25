# Stone-Age.io website

The public website: a static multi-page site built with Vue 3, Vite and Tailwind.

```bash
npm install
npm run dev      # local server with hot reload
npm run build    # writes dist/
```

Each page has an HTML entry at the root, a script in `src/pages/` and a view in
`src/views/`. A new page also needs an entry in `vite.config.js` and
`public/sitemap.xml`.

Screenshots are in `public/images/`. The ones with a light and a dark version
follow the site theme, so recapture both together.
