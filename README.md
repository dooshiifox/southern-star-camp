# Southern Star Camp

The source code for the Southern Star Camp website, a bi-annual event held for
furries in the South Island of Aotearoa.

This is made with Svelte because its what I enjoy using and makes some parts
like image optimisation and any interactivity simple. For the most part you can
treat it like vanilla HTML though, should you want to contribute and not have
experience.

## Developing

Make sure `node` and `npm` are installed. Then just run `npm run dev` and navigate to <http://localhost:5173>

### Pages take so long to load in development

Yeah this is from Svelte (or more specifically a Vite plugin) optimising the images. If you're loading the gallery page, expect to reload the page a few times before it works.
