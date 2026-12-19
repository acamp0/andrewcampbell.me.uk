# andrewcampbell.me.uk

Personal portfolio and digital garden, built with Quartz 5. The existing
Obsidian vault's contents live in Quartz's standard `content/` directory, which
is the source of published content.

## Local development

Requires Node.js 24 and npm.

```sh
npm ci
npx quartz plugin install
npx quartz build --serve
```

Quartz serves the site at `http://localhost:8080`. To create a production build
without starting the development server:

```sh
npx quartz build
```

The generated site is written to `public/`.

## Deployment

GitHub Actions builds and deploys `public/` to GitHub Pages when changes are
pushed to `main`, or when the workflow is started manually. Set the repository's
Pages source to **GitHub Actions**. Quartz writes the `CNAME` file for
`andrewcampbell.me.uk` as part of the build.

The Quartz integration is documented in
[`specs/components/quartz-integration.md`](specs/components/quartz-integration.md).
