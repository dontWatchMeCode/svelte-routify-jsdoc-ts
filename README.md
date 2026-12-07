# Svelte Routify Starter

Svelte 4 with file-based routing from Routify 2, built by Vite and styled with Tailwind CSS
and Sass. The code is plain JavaScript, and `jsconfig.json` enables `checkJs`.

## Run

```bash
npm install
npm run dev
```

`npm run build` runs the Routify build and then `vite build`, writing the site to `dist/`.
`npm run preview` serves that build and `npm run format` runs Prettier over the project.

## Routes

Pages are files in `src/pages`: `index.svelte` serves `/`, `path/[path].svelte` serves
`/path/<name>`, and `_fallback.svelte` is the 404 page. A new file in `src/pages` becomes a
route on the next dev build; there is no route table to edit.

## License

Public domain under the [Unlicense](LICENSE).
