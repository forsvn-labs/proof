# Proof SDK (FORSVN fork)

Use this FORSVN fork of [Proof SDK](https://github.com/EveryInc/proof-sdk) to
edit Markdown with an agent on your computer. The [Conquistador review
panel and routes](docs/conquistador-review.md) let you preview a draft and
record approval for its exact text. The server listens on `127.0.0.1`.

For the hosted product, use [Proof](https://proofeditor.ai) by [Every](https://every.to).

## Quick start

1. Use Node.js 22 or 24 and npm. Run `npm ci` in the repository root.
2. Run `npm run build` to create the editor for document links.
3. Run `npm run serve`. Wait for `listening on http://127.0.0.1:4000`.
4. In a second terminal, run `npm run demo:agent`. Look for `"commentPosted": true`.
5. Open the printed `shareUrl`. Find the comment on **stronger opening**.

## Explore

- [Use the editor and agent](FEATURES.md) · [Check release status](CHANGELOG.md)
- [Our mission](VISION.md) · [Latest work](PROGRESS.md)
- [System map](ANATOMY.md) · [Design rules](DESIGN.md) · [Original files](BINARY.md)

## What Is Included

- Collaborative markdown editor with provenance tracking
- Comments, suggestions, and rewrite operations
- Realtime collaboration server
- Agent HTTP bridge for state, marks, edits, presence, and events
- A small example app under `apps/proof-example`

## Workspace Layout

- `packages/doc-core`
- `packages/doc-editor`
- `packages/doc-server`
- `packages/doc-store-sqlite`
- `packages/agent-bridge`
- `apps/proof-example`
- `server`
- `src`

## Local Development

Use the [quick start](#quick-start) for the locked dependencies and local
server. To update dependencies and the npm lockfile, run:

```bash
npm install
```

Start the live editor for development:

```bash
npm run dev
```

Vite serves the editor on `http://localhost:3000`. Keep `npm run serve`
running on `http://127.0.0.1:4000`. Rebuild to update the editor at `/d/:slug`.

## Core Routes

Canonical Proof SDK routes:

- `POST /documents`
- `GET /documents/:slug/state`
- `GET /documents/:slug/snapshot`
- `POST /documents/:slug/edit`
- `POST /documents/:slug/edit/v2`
- `POST /documents/:slug/ops`
- `POST /documents/:slug/presence`
- `GET /documents/:slug/events/pending`
- `POST /documents/:slug/events/ack`
- `GET /documents/:slug/bridge/state`
- `GET /documents/:slug/bridge/marks`
- `POST /documents/:slug/bridge/comments`
- `POST /documents/:slug/bridge/suggestions`
- `POST /documents/:slug/bridge/rewrite`
- `POST /documents/:slug/bridge/presence`

Compatibility aliases remain mounted for the hosted product, but the routes above are the public SDK surface.

## Build

```bash
npm run build
```

The build outputs the web bundle to `dist/` and writes `dist/web-artifact-manifest.json`.

## Tests

```bash
npm test
```

## Docs

- [Agent contract](AGENT_CONTRACT.md)
- [Agent reference](docs/agent-docs.md)
- [Proof skill](docs/proof.SKILL.md)
- [Public SDK boundaries](docs/adr/2026-03-proof-sdk-public-core.md)

## Contributing

Report problems in the [fork’s issue tracker](https://github.com/forsvn-labs/proof/issues).
Include steps to reproduce the problem with a sample draft. For code changes,
run `npm test` and `npm run build`. Describe the result in your pull request.

## License

The upstream [MIT license](LICENSE) applies. See the [notice](NOTICE) and
[trademark rules](TRADEMARKS.md).
