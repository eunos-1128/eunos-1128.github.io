# Repository Guidelines

## Project structure

This repository is a single-page portfolio built with Jekyll and Gulp.

- `_config.yml` contains site and profile settings.
- `index.html`, `_layouts/`, and `_includes/` define the page structure and content.
- `src/` contains source styles, JavaScript, fonts, and images.
- Gulp tasks compile or copy files from `src/` into `assets/`.

## Making changes

- Edit page content in `_includes/` and site settings in `_config.yml`.
- For styles, scripts, fonts, or images, prefer the corresponding source under `src/` and run its Gulp task to update `assets/`.
- Keep changes focused and follow the conventions of nearby files. Avoid adding dependencies unless needed.

## Local development

- Install Node.js and Jekyll, then run `npm install`.
- `npm run dev` runs Gulp's default task: it builds assets and the Jekyll site, starts BrowserSync, and watches for changes.

## Validation

- Run `jekyll build` after changing page content, layouts, or configuration.
- After changing files under `src/`, run the corresponding task (for example, `npx gulp sass` or `npx gulp js`).
- The repository has no dedicated test or lint scripts.
