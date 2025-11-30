This is a [Next.js](https://nextjs.org) project bootstrapped with [`create-next-app`](https://nextjs.org/docs/app/api-reference/cli/create-next-app).

## Getting Started

First, run the development server:

```bash
npm run dev
# or
yarn dev
# or
pnpm dev
# or
bun dev
```

Open [http://localhost:3000](http://localhost:3000) with your browser to see the result.

You can start editing the page by modifying `app/page.tsx`. The page auto-updates as you edit the file.

This project uses [`next/font`](https://nextjs.org/docs/app/building-your-application/optimizing/fonts) to automatically optimize and load [Geist](https://vercel.com/font), a new font family for Vercel.

## Learn More

To learn more about Next.js, take a look at the following resources:


You can check out [the Next.js GitHub repository](https://github.com/vercel/next.js) - your feedback and contributions are welcome!

## Deploy on Vercel

The easiest way to deploy your Next.js app is to use the [Vercel Platform](https://vercel.com/new?utm_medium=default-template&filter=next.js&utm_source=create-next-app&utm_campaign=create-next-app-readme) from the creators of Next.js.

Check out our [Next.js deployment documentation](https://nextjs.org/docs/app/building-your-application/deploying) for more details.

## Docker

Build a production image and run it locally:

Windows `cmd.exe` example:

```cmd
docker build -t next-practice .
docker run --rm -p 3000:3000 next-practice
```

Or use Docker Compose:

```cmd
docker compose up --build
```

Then open http://localhost:3000

### Development (Docker Compose)

Use the development compose file to run the app inside a container while mounting your source directory. The container will install dependencies and start Next in dev mode bound to `0.0.0.0`.

Windows `cmd.exe` example:

```cmd
docker compose -f docker-compose.dev.yml up --build
```

This mounts the project into the container and exposes port `3000` so you can iterate as usual.

### Continuous integration

A GitHub Actions workflow (`.github/workflows/ci-docker.yml`) has been added to run `npm ci`, `npm run build`, and build a Docker image. On pushes to `main` the workflow will attempt to push the built image to GitHub Container Registry (`ghcr.io/${{ github.repository }}`). The workflow uses the default `GITHUB_TOKEN` to authenticate; if you want the image pushed to a different registry, update the workflow with the appropriate registry/login secrets.

