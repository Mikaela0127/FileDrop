# FileDrop

[![Star this project](https://img.shields.io/badge/Star_this_project-f0b429?style=for-the-badge&logo=github&logoColor=1f2328)](https://github.com/Mikaela0127/FileDrop)

Private file sharing with links that expire. Files go straight from the browser
to object storage, so the app server never handles the file data.

![File activity page: each file with its status, expiry time and download count](docs/images/file-activity.webp)

**Live:** <https://filedrop.mikaela79.com>. Only the owner can upload, so the
screenshots here show the signed-in pages running on test data: the files and
the server's responses are made up.

## How it works

```mermaid
sequenceDiagram
    participant O as Owner's browser
    participant A as FileDrop
    participant R as Cloudflare R2
    participant V as Visitor
    O->>A: Ask to upload (name, type, size, expiry)
    A-->>O: Upload URL, valid for 15 minutes
    O->>R: Send the file
    O->>A: Upload finished
    A->>R: Check the stored size and type
    A-->>O: File is ready to share
    V->>A: Open the share link
    A-->>V: Redirect to a download URL, valid for 5 minutes at most
    V->>R: Download the file
```

![Upload page after a finished upload, showing the share link](docs/images/upload-ready.webp)

## What I built

- **Direct uploads, checked afterwards.** Files of up to 3 GB skip the app
  server. A file can be downloaded only after the server has checked the size
  and type of what was stored.
- **Share links treated as passwords.** Each link holds a 256-bit random token.
  The database keeps only a SHA-256 hash for lookup and an AES-256-GCM encrypted
  copy, so the owner can get a link back and keys can be rotated.
- **Safe cleanup.** Expired links stop working at once. A scheduled job then
  deletes the files. It claims each file with a 15-minute lease, so overlapping
  runs do not finish the same file twice, and failed deletes are retried.
- **Deploys that stop on a bad config.** A release gate checks the production
  settings and applies database migrations before the app may start.
- **Tests at three levels.** 300+ unit tests, integration tests against real
  PostgreSQL, and browser tests of the main flows.

## Known limits

- Each upload is a single request. If the connection drops, the upload has to
  start over.
- Download counts show how many downloads were authorized, not how many
  finished.
- There is one owner account. This is not a multi-user service.

The reasons behind these choices are in 19 short
[design decision records](docs/decisions).

## Stack

Next.js 16 · React 19 · TypeScript · PostgreSQL with Prisma · Cloudflare R2 ·
Docker · Vitest · Playwright

## Run it locally

Requires Node.js 24, pnpm 11 and Docker.

```bash
cp .env.example .env
pnpm install
pnpm db:up
pnpm db:generate
pnpm db:migrate:deploy
pnpm dev
```

Uploads also need an owner passphrase, a share-link key and a private R2 bucket.
The [development guide](docs/development.md) covers all three. To run it on your
own server, see [the VPS guide](docs/deployment/vps-docker.md).

## Documentation

- [Documentation index](docs/README.md): features, architecture, deployment and
  operations
- [Changelog](CHANGELOG.md) · [Contributing](CONTRIBUTING.md) ·
  [Security policy](SECURITY.md)

`v1.0.1` is the latest tagged release; `main` has moved ahead of it since.

## License

[MIT](LICENSE)
