# Website

This website is built using [Docusaurus 2](https://docusaurus.io/), a modern static website generator.

### Installation

```
$ yarn
```

### Local Development

```
$ yarn start
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.

### Build

```
$ yarn build
```

This command generates static content into the `build` directory and can be served using any static contents hosting service.

### Deployment

Pushing to `main` builds the Docusaurus site and deploys the generated `build/` directory to GitHub Pages using the workflow in `.github/workflows/deploy.yml`.

In the repository settings, set **Pages → Build and deployment → Source** to **GitHub Actions**. The Docusaurus output, rather than the repository root and its README, will then be published.
